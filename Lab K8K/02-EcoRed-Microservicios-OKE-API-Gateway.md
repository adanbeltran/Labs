# Taller 2. Despliegue de microservicios EcoRed en OKE con OCI API Gateway

<a id="inicio"></a>

## Tabla de contenido

- [Fase 1. Fundamentos y arquitectura del despliegue](#fase-1)
  - [1.1. Arquitectura que se implementará](#1-1)
  - [1.2. De las imágenes OCIR a los Pods](#1-2)
  - [1.3. Services y balanceadores de carga](#1-3)
  - [1.4. Configuración y seguridad de las API](#1-4)
  - [1.5. Secuencia de trabajo](#1-5)
- [Fase 2. Despliegue interno de EcoRed en Kubernetes](#fase-2)
  - [2.1. Recuperar el entorno del Taller 1](#2-1)
  - [2.2. Preparar los archivos y recuperar las imágenes](#2-2)
  - [2.3. Crear o verificar el Secret de OCIR](#2-3)
  - [2.4. Preparar la subred privada de balanceadores](#2-4)
  - [2.5. Configurar el NSG de los nodos y permisos IAM](#2-5)
  - [2.6. Autorizar el acceso a MongoDB y Oracle](#2-6)
  - [2.7. Migrar la configuración de EcoRed](#2-7)
  - [2.8. Crear ConfigMaps y Secrets](#2-8)
  - [2.9. Crear los Services internos](#2-9)
  - [2.10. Desplegar los tres componentes](#2-10)
  - [2.11. Comprobar distribución y comunicación interna](#2-11)
- [Fase 3. Publicación, seguridad y pruebas de EcoRed](#fase-3)
  - [3.1. Aprovisionar los tres Load Balancers](#3-1)
  - [3.2. Obtener las IP y verificar los backends](#3-2)
  - [3.3. Configurar Django y el origen del frontend](#3-3)
  - [3.4. Crear el NSG de OCI API Gateway](#3-4)
  - [3.5. Crear el API Gateway público](#3-5)
  - [3.6. Configurar las rutas y autenticación Firebase](#3-6)
  - [3.7. Actualizar el frontend](#3-7)
  - [3.8. Verificar seguridad, autenticación y persistencia](#3-8)
  - [3.9. Guardar los datos para el Taller 3 y diagnosticar errores](#3-9)
- [Entregables y criterios de evaluación](#entregables)
- [Referencias](#referencias)

---

**Caso de estudio:** EcoRed Circular.  
**Objetivo:** desplegar Frontend, Companies y Materials sobre el clúster OKE de dos Worker Nodes del Taller 1, publicar el frontend mediante un balanceador público y proteger los microservicios con dos balanceadores privados y OCI API Gateway.

**Continuidad:** [Taller 1. Creación y configuración de un clúster Kubernetes en OCI](https://github.com/adanbeltran/Labs/blob/main/Lab%20K8K/01-EcoRed-Creacion-Cluster-OKE.md). Se utilizará el inventario `infraestructura-oke.md` creado en 2.13. Se conservan las imágenes propias de OCIR, Firebase y las bases de datos externas. No se ejecutará `docker build` ni se creará otro clúster.

**Referencia técnica:** [Taller 06 del semestre anterior](https://github.com/adanbeltran/ecored-oci-cloud-native/blob/main/talleres-ecored-cloud-native/taller-06/06-EcoRed-Microservicios-OKE-API-Gateway.md). Esta nueva guía adapta sus plantillas a los recursos generados por Quick Create y traslada las pruebas de escalamiento, resiliencia y mantenimiento al Taller 3.

<a id="fase-1"></a>
## Fase 1. Fundamentos y arquitectura del despliegue

<a id="1-1"></a>
### 1.1. Arquitectura que se implementará

<img width="2091" height="1956" alt="image" src="https://github.com/user-attachments/assets/9f8fef6d-4d29-4276-9267-e6975b494a74" />


En este taller se agregan los componentes de aplicación a la infraestructura creada en el Taller 1. El plano de control es administrado por Oracle; los Worker Nodes ejecutan los seis Pods de aplicación. Los Services y los balanceadores conectan clientes con las réplicas. La distribución de Pods dibujada es la inicial deseada, no una asignación rígida.

| Componente | Imagen del inventario | Puerto del contenedor | Datos |
|---|---|---:|---|
| Frontend | Imagen propia de React/Vite/Nginx | 80 | Sin base de datos |
| Companies | Imagen propia de Django REST | 8001 | MongoDB Atlas |
| Materials | Imagen propia de Node.js/Express | 8002 | Oracle Autonomous Database |
| OCI API Gateway | Servicio gestionado, no imagen | 443 público | Firebase JWT |

El gateway Node.js del taller de Docker no se despliega. OCI API Gateway asume sus funciones. Los Pods de Materials llaman a Companies mediante DNS interno para validar la empresa.

<a id="1-2"></a>
### 1.2. De las imágenes OCIR a los Pods

<img width="2529" height="793" alt="02-deployment-service" src="https://github.com/user-attachments/assets/cb7a8dea-2e8d-4cbf-bf30-512c3319a581" />


Un Deployment describe la imagen y el número de réplicas deseado. Su ReplicaSet mantiene ese número de Pods. Se crearán dos réplicas por componente y se favorecerá una por nodo mediante `topologySpreadConstraints`. Cada Pod contiene un contenedor y recibe su configuración al iniciar.

- `requests`: CPU y memoria solicitadas para programar el Pod.
- `limits`: límites de recursos del contenedor.
- `startupProbe`, `readinessProbe` y `livenessProbe`: comprobaciones de inicio, disponibilidad para recibir tráfico y funcionamiento del proceso.

Los valores de CPU se reutilizarán en el Taller 3 para el HPA. No se configurará todavía el escalamiento automático.

<a id="1-3"></a>
### 1.3. Services y balanceadores de carga

```mermaid
flowchart LR
  B[Cliente / API Gateway] --> L[OCI Load Balancer]
  L --> N[Backend de OCI / NodePort]
  N --> S[Service de Kubernetes]
  S --> P1[Pod Ready 1]
  S --> P2[Pod Ready 2]
```

| Service | Primera comprobación (fase 2) | Publicación (fase 3) |
|---|---|---|
| ecored-frontend | ClusterIP :80 | LoadBalancer público :80; :443 con TLS |
| ecored-companies | ClusterIP :8001 | LoadBalancer privado :8001 |
| ecored-materials | ClusterIP :8002 | LoadBalancer privado :8002 |

`LoadBalancer` conserva la IP interna y el nombre DNS del Service. El controlador de OCI aprovisiona el balanceador externo a Kubernetes. Los backends pueden ser nodos y NodePorts, según la configuración; la distribución hacia los Pods se verifica también con EndpointSlices. No se deben fijar IP de Pods ni confundir el endpoint administrativo de Kubernetes (6443) con OCI API Gateway (443).

<a id="1-4"></a>
### 1.4. Configuración y seguridad de las API

<img width="3662" height="539" alt="03-gateway-seguridad" src="https://github.com/user-attachments/assets/32ec4e94-d629-434e-a392-02c8d0e45c82" />



ConfigMaps almacenan valores de configuración; Secrets contienen credenciales (Base64 no es cifrado). Firebase entrega un ID token; OCI API Gateway valida firma, emisor y audiencia y sobrescribe `X-User-Id` a partir del claim `sub`. Los microservicios aplican la autorización de negocio. CORS permite las solicitudes del origen del frontend; no sustituye la autenticación. Las reglas de red limitan el acceso a los servicios privados. El taller usa una VCN dedicada y HTTP en los tramos privados; para producción se debe proteger además la comunicación interna y evitar que workloads no confiables puedan suplantar encabezados.

<a id="1-5"></a>
### 1.5. Secuencia de trabajo

<img width="2642" height="311" alt="04-fases" src="https://github.com/user-attachments/assets/ca034331-10a9-4ae5-8490-6a5c29d739bb" />



Primero se comprueba que los contenedores arrancan y se comunican por los Services. Solo después se crean los balanceadores y el Gateway. Así, si falla la aplicación, es posible determinar en qué capa está el problema.

**Relación con Twelve-Factor App:** reutilización de imágenes (II, V, X), configuración externa (III), servicios de datos externos (IV), procesos y puertos (VI, VII), dos réplicas (VIII) y logs para diagnóstico (XI). La recuperación y escalabilidad automática se demostrarán en el Taller 3.

[↑ Volver a la tabla de contenido](#inicio)

---

<a id="fase-2"></a>
## Fase 2. Despliegue interno de EcoRed en Kubernetes

Todos los comandos de esta fase y de la fase 3 se ejecutan en **OCI Cloud Shell (Bash)** conectado a la red privada del Taller 1, salvo que se indique otra ubicación. Las rutas son relativas a `~/ecored-kubernetes/taller-02-oke`. Sustituya los valores `REEMPLAZAR` y use los OCID reales. No copie IP de las figuras.

<a id="2-1"></a>
### 2.1. Recuperar el entorno del Taller 1

1. Abra OCI Console en la región del clúster y el compartimento utilizado anteriormente.
2. Abra Cloud Shell y seleccione el acceso de red privada a la VCN del clúster, como en el Taller 1, apartado 2.8.
3. Ejecute:

```bash
cd "$HOME/ecored-kubernetes"
export KUBECONFIG="$HOME/.kube/ecored-oke.config"
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespace ecored
kubectl get deployments,pods,services -n ecored
```

Compruebe dos nodos `Ready` y el namespace `ecored`. No debe haber aplicaciones de otros talleres en el namespace. Si existen, identifique su propietario y consulte al docente antes de modificarlas. No borre workloads ni recursos compartidos. Si perdió el kubeconfig, regenérelo desde **OKE → ecored-oke → Access Cluster** como en 2.9 del Taller 1.

Consulte el inventario local:

```bash
cat infraestructura-oke.md
```

**Evidencia 1:** dos nodos Ready y namespace activo. Oculte detalles internos innecesarios.

<a id="2-2"></a>
### 2.2. Preparar los archivos y recuperar las imágenes

Descargue la carpeta completa del Taller 2 publicada por el docente (o el ZIP del taller), no solamente el Markdown. Descomprímala en el equipo local y suba la carpeta `taller-02-oke` a `~/ecored-kubernetes` usando **Cloud Shell → Upload**; puede subir el ZIP y descomprimirlo allí. Si el ZIP se subió a `$HOME`:

```bash
cd "$HOME/ecored-kubernetes"
unzip "$HOME/Taller-02-OKE.zip"
cd taller-02-oke
ls -la
ls config k8s oci
```

Si ya se encuentra descomprimida, solo cambie de directorio. No sobrescriba archivos de trabajo existentes. El paquete incluye:

| Carpeta | Función |
|---|---|
| `config/` | Variables reutilizables y plantillas sin secretos reales |
| `k8s/` | Deployments, Services internos y Services LoadBalancer |
| `oci/` | Reglas NSG, políticas IAM y especificación de API Gateway |
| `recursos/` | Infografías de la fase 1 |

Cree el archivo de infraestructura sin sobrescribir una copia existente:

```bash
umask 077
cp -n config/infra.env.example config/infra.env
nano config/infra.env
```

Complete región, compartimento, clúster, VCN, subred pública de Load Balancers, subred de nodos, IP del NAT e imágenes según el inventario. Deje pendientes `PRIVATE_LB_SUBNET_OCID` y `WORKLOADS_NSG_OCID` hasta 2.4 y 2.5. Use nombres completos como `gru.ocir.io/MI_NAMESPACE/ecored/companies:1.0` o la ruta real `ecored/ecored-companies:1.0` si esa fue la utilizada. No cambie de etiqueta ni de arquitectura sin verificarla.

Guarde en nano con `Ctrl+O`, Enter y `Ctrl+X`. Cargue sus variables no confidenciales:

```bash
source config/infra.env
export OCI_CLI_REGION="$REGION"
printf 'Companies: %s\nMaterials: %s\nFrontend: %s\n' "$COMPANIES_IMAGE" "$MATERIALS_IMAGE" "$FRONTEND_IMAGE"
oci ce cluster get --cluster-id "$CLUSTER_OCID" --query 'data.{name:name,state:"lifecycle-state"}'
```

En OCI, abra **Developer Services → Container Registry** y verifique las tres rutas y tags. Si una imagen falta, recupérela desde Docker Hub con los comandos `docker pull`, `docker tag` y `docker push` del taller anterior, desde su entorno Docker local; no reconstruya una imagen que ya funciona. Elija imágenes compatibles con la arquitectura de los nodos identificada en el Taller 1.

**Evidencia 2:** las tres imágenes OCIR y sus tags. No publique credenciales.

<a id="2-3"></a>
### 2.3. Crear o verificar el Secret de OCIR

Los repositorios privados requieren autorización. Compruebe si existe el Secret:

```bash
kubectl get secret ocir-secret -n ecored
```

Si existe y sigue siendo válido, reutilícelo. Si no existe, use el Auth Token de OCIR del taller previo (o genere uno en el perfil de OCI → Auth Tokens). Introduzca el nombre de usuario exactamente como en `docker login` (incluye namespace y, cuando aplique, dominio de identidad).

```bash
source config/infra.env
read -r -p 'Usuario completo OCIR: ' OCIR_USER
read -r -s -p 'Auth Token OCIR: ' OCIR_TOKEN; echo
kubectl create secret docker-registry ocir-secret -n ecored \
  --docker-server="$OCIR_HOST" --docker-username="$OCIR_USER" \
  --docker-password="$OCIR_TOKEN" --dry-run=client -o yaml | kubectl apply -f -
unset OCIR_TOKEN OCIR_USER
kubectl get secret ocir-secret -n ecored
```

Detenga la grabación al ingresar credenciales. No utilice `kubectl get secret -o yaml` como evidencia. Si el token venció, repita este bloque para reemplazarlo.

<a id="2-4"></a>
### 2.4. Preparar la subred privada de balanceadores

En el Taller 1 Quick Create generó una subred pública de balanceadores y una subred privada de nodos. Para no mezclar los backends con la infraestructura de los nodos, se agrega una **subred regional privada exclusiva de los dos Load Balancers internos**, dentro de la misma VCN.

1. En OCI, abra **Networking → Virtual Cloud Networks → VCN del inventario**.
2. Consulte las subredes y CIDR existentes, incluyendo la subred de Pods si el clúster usa networking nativo VCN. Identifique un rango libre dentro del CIDR de la VCN (por ejemplo, un `/24` libre; no copie un rango ocupado).
3. Abra **Security Lists → Create Security List**, nombre `ecored-private-lb-sl`. No agregue reglas abiertas ni seleccione la lista por defecto con reglas amplias. Las reglas del LB serán administradas por NSG en 3.1. Conserve los controles necesarios de red definidos por el administrador.
4. Abra **Subnets → Create Subnet** y complete:

| Campo | Valor |
|---|---|
| Name | `ecored-private-lb-subnet` |
| Subnet Type | Regional |
| IPv4 CIDR | Rango libre de la VCN, validado en el paso anterior |
| Subnet Access | Private Subnet |
| Route Table | Tabla privada existente, con rutas de la VCN y NAT/Service Gateway si corresponde |
| Security List | `ecored-private-lb-sl` |
| DHCP options | Las de la VCN |

5. Cree la subred y espere estado Available. Copie su OCID a `PRIVATE_LB_SUBNET_OCID` en `config/infra.env`.
6. Verifique los atributos desde Cloud Shell:

```bash
source config/infra.env
oci network subnet get --subnet-id "$PRIVATE_LB_SUBNET_OCID" \
  --query 'data.{name:"display-name",cidr:"cidr-block",vcn:"vcn-id",private:"prohibit-public-ip-on-vnic"}'
oci network subnet get --subnet-id "$PUBLIC_SUBNET_OCID" \
  --query 'data.{name:"display-name",cidr:"cidr-block",vcn:"vcn-id",private:"prohibit-public-ip-on-vnic"}'
```

Ambas subredes deben pertenecer a la VCN del Taller 1; la primera debe ser privada y la segunda pública. La subred pública existente alojará también el API Gateway en este laboratorio. En producción se recomienda evaluar una subred dedicada al Gateway y reglas más específicas.

<a id="2-5"></a>
### 2.5. Configurar el NSG de los nodos y permisos IAM

El taller del semestre anterior empleaba `ecored-workloads-nsg`, que ya existía en aquella VCN. En esta VCN nueva, compruebe primero si existe un NSG adecuado. Si no existe:

1. Abra **Networking → Virtual Cloud Networks → VCN del Taller 1 → Network Security Groups → Create Network Security Group**.
2. Asigne el nombre `ecored-workloads-nsg`. No agregue permisos amplios: OKE administrará las reglas de los balanceadores. Conserve las reglas existentes del clúster.
3. Abra **Compute → Instances**. Seleccione el primer Worker Node identificado en el Taller 1 → **Attached VNICs → VNIC principal → Network Security Groups → Edit**. Agregue el NSG nuevo **sin quitar** los existentes. Repita para el segundo nodo. Si el Node Pool permite configurar NSG, incorpórelo también conservando la configuración anterior, de modo que futuros nodos lo reciban; no fuerce el reemplazo de nodos para este taller.
4. Copie el OCID del NSG en `WORKLOADS_NSG_OCID` de `config/infra.env`.

```bash
source config/infra.env
oci network nsg vnics list --nsg-id "$WORKLOADS_NSG_OCID" --all --output table
```

Identifique las VNIC principales de **ambos** nodos; no basta con que haya alguna VNIC asociada. Para el flujo con NodePorts se usará este NSG como backend de los Load Balancers. Si la configuración particular del clúster utiliza backends directos a Pods, valide también los controles de la subred/NSG de Pods con el administrador.

El controlador de OKE requiere permisos para crear NSG de balanceadores y gestionar sus reglas. Genere la plantilla de política:

```bash
sed "s|__COMPARTMENT_NAME__|${COMPARTMENT_NAME}|g" \
  oci/oke-nsg-policy.template.txt > oci/oke-nsg-policy.txt
cat oci/oke-nsg-policy.txt
```

El administrador debe ingresar a **Identity & Security → Policies**, comprobar si esos permisos ya existen y, solo si faltan, crear una política en el compartimento padre apropiado. La plantilla sigue los ejemplos de Oracle; el administrador puede restringirla más al clúster específico. No duplique políticas, ni solicite permisos generales de administración de tenancy. Confirme la propagación antes de crear Services LoadBalancer.

**Evidencia 3:** subred privada de LB, NSG y asociación a los dos nodos, sin modificar el acceso administrativo existente.

<a id="2-6"></a>
### 2.6. Autorizar el acceso a MongoDB y Oracle

La IP pública de salida del NAT Gateway de la nueva VCN puede ser diferente de la utilizada por Container Instances. Consulte los NAT de la VCN:

```bash
source config/infra.env
oci network nat-gateway list --compartment-id "$COMPARTMENT_OCID" \
  --vcn-id "$VCN_OCID" --all --query 'data[].{name:"display-name",ip:"nat-ip",state:"lifecycle-state"}'
printf 'NAT del inventario: %s\n' "$NAT_IP"
```

Compruebe en la tabla de rutas de la subred que corresponda al origen efectivo de salida (nodos o Pods, según el networking), que la ruta a Internet utiliza el NAT identificado. Actualice `NAT_IP` si cambió.

**MongoDB Atlas:** abra el proyecto utilizado anteriormente → **Network Access / IP Access List → Add IP Address** → agregue `NAT_IP/32` → Confirm. Mantenga la URI y credenciales anteriores; no abra `0.0.0.0/0`.

**Oracle Autonomous Database:** abra la base utilizada por Materials → configuración de red / Access Control List → Edit → agregue la IP del NAT cuando se use un endpoint público con ACL → Update. No cambie el descriptor TLS que ya funciona. Si la base utiliza endpoint privado, en lugar del NAT se requiere conectividad privada y DNS entre las redes; coordínelo con el docente. No convierta una base privada en pública para resolver un problema de red.

Estas autorizaciones no sustituyen las pruebas de conexión que se harán en 2.11 y 3.8. No elimine reglas de otros entornos sin autorización.

<a id="2-7"></a>
### 2.7. Migrar la configuración de EcoRed

En el directorio del taller, cree copias de las plantillas:

```bash
umask 077
for NAME in companies-config companies-secrets materials-config materials-secrets frontend-config; do
  cp -n "config/${NAME}.env.example" "config/${NAME}.env"
done
```

Abra cada archivo con `nano config/NOMBRE.env`. Copie los valores de los `.env` del taller de Container Instances que funcionaron. No utilice credenciales del docente ni publique los archivos.

| Archivo | Qué copiar o cambiar |
|---|---|
| `companies-config.env` | `MONGODB_DB_NAME`, `DJANGO_DEBUG=False`, hosts iniciales y puerto 8001 |
| `companies-secrets.env` | `DJANGO_SECRET_KEY` estable y `MONGODB_URI` completa |
| `materials-config.env` | `HOST=0.0.0.0`, `PORT=8002`, `COMPANIES_SERVICE_URL=http://ecored-companies:8001/api` |
| `materials-secrets.env` | `ORACLE_USER`, `ORACLE_PASSWORD`, `ORACLE_CONNECT_STRING` |
| `frontend-config.env` | Las cuatro variables de Firebase; mantener URL API provisional |

La URL de Companies **no** debe usar `127.0.0.1`: los dos microservicios ahora están en Pods distintos. Utilice una variable por línea, sin comillas ni espacios alrededor de `=`, con el descriptor Oracle en una sola línea. El taller anterior empleaba conexión TLS sin Wallet; si su imagen exige Wallet, deberá adaptar el Deployment para montar sus archivos como Secret en la ruta que espera la imagen, antes de continuar. No suponga que basta con copiar el descriptor.

Verifique que no quedan valores de ejemplo, sin mostrar su contenido:

```bash
for NAME in companies-config companies-secrets materials-config materials-secrets frontend-config; do
  if grep -q REEMPLAZAR "config/${NAME}.env"; then
    printf 'PENDIENTE: %s\n' "$NAME"
  else
    printf 'REVISADO: %s\n' "$NAME"
  fi
done
```

Compruebe también que los valores obligatorios no estén vacíos. No continúe si falta configuración real.

<a id="2-8"></a>
### 2.8. Crear ConfigMaps y Secrets

```bash
for NAME in companies materials frontend; do
  kubectl create configmap "$NAME-config" -n ecored \
    --from-env-file="config/$NAME-config.env" \
    --dry-run=client -o yaml | kubectl apply -f -
done
for NAME in companies materials; do
  kubectl create secret generic "$NAME-secrets" -n ecored \
    --from-env-file="config/$NAME-secrets.env" \
    --dry-run=client -o yaml | kubectl apply -f -
done
kubectl get configmaps,secrets -n ecored
```

Verifique los tres ConfigMaps, los dos Secrets de aplicación y `ocir-secret`. La creación mediante `--dry-run=client -o yaml | kubectl apply` permite repetir el procedimiento sin eliminar los recursos. No imprima Secrets.

<a id="2-9"></a>
### 2.9. Crear los Services internos

Antes de ejecutar las aplicaciones, cree sus nombres DNS estables. Esto evita que Materials intente localizar Companies antes de que exista el Service.

```bash
cat k8s/services-internos.yaml
kubectl apply -f k8s/services-internos.yaml
kubectl get services -n ecored
```

Identifique los tres Services de tipo `ClusterIP` y los puertos 80, 8001 y 8002. Todavía no deben existir Load Balancers de OCI para estos Services. Revise `selector` y `targetPort`: el selector coincide con la etiqueta del Pod y el puerto `http` coincide con el puerto nombrado en el Deployment.

<a id="2-10"></a>
### 2.10. Desplegar los tres componentes

Abra `k8s/deployments.template.yaml` y ubique `replicas: 2`, `image`, `envFrom`, `resources`, `readinessProbe` y `topologySpreadConstraints`. No es necesario escribir todo el YAML desde cero.

Renderice las referencias reales de las imágenes:

```bash
source config/infra.env
sed -e "s|__COMPANIES_IMAGE__|$COMPANIES_IMAGE|g" \
    -e "s|__MATERIALS_IMAGE__|$MATERIALS_IMAGE|g" \
    -e "s|__FRONTEND_IMAGE__|$FRONTEND_IMAGE|g" \
    k8s/deployments.template.yaml > k8s/deployments-resolved.yaml
```

Compruebe las tres referencias y que no queden marcadores ni valores de ejemplo:

```bash
grep 'image:' k8s/deployments-resolved.yaml
if grep -nE '__[A-Z_]+__|REEMPLAZAR' k8s/deployments-resolved.yaml; then
  echo 'ERROR: corregir los marcadores antes de continuar'
else
  kubectl apply --dry-run=server -f k8s/deployments-resolved.yaml && \
  kubectl apply -f k8s/deployments-resolved.yaml
fi
```

Espere el arranque y verifique cada Deployment:

```bash
for NAME in companies materials frontend; do
  kubectl rollout status "deployment/ecored-$NAME" -n ecored --timeout=5m || break
done
kubectl get deployments,replicasets,pods -n ecored -o wide
```

Resultado: tres Deployments `2/2` disponibles y seis Pods `1/1 Running`. Si un Pod queda pendiente, no continúe con los Load Balancers. Consulte `kubectl describe pod NOMBRE -n ecored` y `kubectl logs NOMBRE -n ecored --tail=50`. Evite mostrar secretos en las grabaciones.

<a id="2-11"></a>
### 2.11. Comprobar distribución y comunicación interna

```bash
kubectl get nodes
kubectl get pods -n ecored -o wide
kubectl get endpointslices -n ecored -o wide
```

La distribución inicial preferida es una réplica de cada componente por nodo. Si no ocurre, revise capacidad y eventos; la regla `ScheduleAnyway` permite otras distribuciones cuando un nodo no tiene capacidad. No fije manualmente los Pods a un servidor.

Utilice el frontend como cliente interno, tal como en el taller anterior:

```bash
kubectl exec -n ecored deployment/ecored-frontend -- \
  sh -c 'wget -S -O- http://ecored-companies:8001/api/health 2>&1'
kubectl exec -n ecored deployment/ecored-frontend -- \
  sh -c 'wget -S -O- http://ecored-materials:8002/api/health 2>&1'
```

Resultado esperado: HTTP 200 de cada endpoint. Si el frontend no incluye `wget`, utilice el Pod de diagnóstico BusyBox del Taller 1, con `kubectl run pruebas -n ecored --image=busybox:1.36 --restart=Never -it --rm -- sh`, y ejecute las mismas URL dentro de él. Elimine únicamente el diagnóstico al terminar.

Estas pruebas comprueban DNS, Service y Pods; no comprueban por sí mismas la persistencia. La prueba CRUD se realiza en 3.8.

**Evidencia 4:** tres Deployments, seis Pods, sus nodos, tres Services y ambas respuestas de salud. Explique el recorrido de una solicitud interna.

[↑ Volver a la tabla de contenido](#inicio)

---

<a id="fase-3"></a>
## Fase 3. Publicación, seguridad y pruebas de EcoRed

<a id="3-1"></a>
### 3.1. Aprovisionar los tres Load Balancers

Se convertirán los Services internos en `LoadBalancer` manteniendo sus nombres y selectores. No se crearán balanceadores manualmente en la consola.

```bash
source config/infra.env
PUBLIC_SUBNET_CIDR=$(oci network subnet get --subnet-id "$PUBLIC_SUBNET_OCID" \
  --query 'data."cidr-block"' --raw-output)
PRIVATE_LB_SUBNET_CIDR=$(oci network subnet get --subnet-id "$PRIVATE_LB_SUBNET_OCID" \
  --query 'data."cidr-block"' --raw-output)
printf 'Pública: %s\nPrivada LB: %s\n' "$PUBLIC_SUBNET_CIDR" "$PRIVATE_LB_SUBNET_CIDR"
```

No continúe si algún valor es vacío, `null` o incorrecto. Guarde los CIDR para la fase 3, sin volver a escribirlos:

```bash
printf 'PUBLIC_SUBNET_CIDR=%s\nPRIVATE_LB_SUBNET_CIDR=%s\n' \
  "$PUBLIC_SUBNET_CIDR" "$PRIVATE_LB_SUBNET_CIDR" > config/network.env
```

Revise `k8s/services-lb.template.yaml`. Las anotaciones indican subred, tipo público/privado, capacidad de referencia de 10 Mbps y gestión de reglas mediante NSG. `loadBalancerSourceRanges` limita las reglas gestionadas de los balanceadores privados al CIDR de la subred pública donde se ubicará API Gateway; no es una autenticación exclusiva del Gateway. No debe haber Security Lists u otros NSG que permitan accesos más amplios por esos puertos.

```bash
sed -e "s|__PUBLIC_SUBNET_OCID__|$PUBLIC_SUBNET_OCID|g" \
    -e "s|__PRIVATE_LB_SUBNET_OCID__|$PRIVATE_LB_SUBNET_OCID|g" \
    -e "s|__WORKLOADS_NSG_OCID__|$WORKLOADS_NSG_OCID|g" \
    -e "s|__PUBLIC_SUBNET_CIDR__|$PUBLIC_SUBNET_CIDR|g" \
    k8s/services-lb.template.yaml > k8s/services-lb-resolved.yaml
if grep -nE '__[A-Z_]+__|REEMPLAZAR' k8s/services-lb-resolved.yaml; then
  echo 'ERROR: revisar valores antes de aplicar'
else
  kubectl apply --dry-run=server -f k8s/services-lb-resolved.yaml && \
  kubectl apply -f k8s/services-lb-resolved.yaml
fi
kubectl get services -n ecored -w
```

Espere a que los tres tengan IP y presione Ctrl+C. El aprovisionamiento puede tardar. No cree otros Services mientras estén pendientes; consulte `kubectl describe service ecored-companies -n ecored` y los eventos si el estado no cambia. Revise cuota, permisos IAM, OCID de subred, NSG y errores del controlador.

<a id="3-2"></a>
### 3.2. Obtener las IP y verificar los backends

```bash
COMPANIES_LB_IP=$(kubectl get svc ecored-companies -n ecored -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
MATERIALS_LB_IP=$(kubectl get svc ecored-materials -n ecored -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
FRONTEND_LB_IP=$(kubectl get svc ecored-frontend -n ecored -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
printf 'Companies: %s\nMaterials: %s\nFrontend: %s\n' "$COMPANIES_LB_IP" "$MATERIALS_LB_IP" "$FRONTEND_LB_IP"
```

Verifique que las IP privadas pertenezcan a la subred de balanceadores internos y que el frontend tenga IP pública. Si alguna está vacía, regrese a 3.1. Guarde los valores:

```bash
printf 'COMPANIES_LB_IP=%s\nMATERIALS_LB_IP=%s\nFRONTEND_LB_IP=%s\n' \
  "$COMPANIES_LB_IP" "$MATERIALS_LB_IP" "$FRONTEND_LB_IP" > config/runtime.env
```

En OCI abra **Networking → Load Balancers**. Identifique cada uno por su IP, entre a **Listeners** y **Backend Sets**. Compruebe puerto, tipo público/privado y salud `OK`. Consulte también `kubectl get svc -n ecored -o wide` y `kubectl get endpointslices -n ecored -o wide`. Si OCI muestra nodos como backends, no significa que haya un único Pod por nodo: los endpoints de Kubernetes muestran los Pods listos. Verifique ambos niveles.

Desde el navegador o Cloud Shell puede comprobar inicialmente `http://IP_PUBLICA_FRONTEND/`. No introduzca credenciales ni tokens en HTTP público.

**Evidencia 5:** tres Load Balancers, sus puertos, tipo de acceso, salud y Services asociados.

<a id="3-3"></a>
### 3.3. Configurar Django y el origen del frontend

Para la prueba integral se requiere un dominio HTTPS válido para el frontend. Utilice el dominio y certificado del equipo/docente (por ejemplo, un dominio DuckDNS con certificado emitido mediante DNS-01). No reutilice una clave privada ajena ni acepte un certificado inválido. Este requisito es una mejora frente al taller anterior, que usaba HTTP público para el frontend.

**Ruta A: frontend público por HTTPS (resultado completo).**

1. En el proveedor DNS actualice el registro A del dominio con `FRONTEND_LB_IP`. Compruebe desde Cloud Shell: `nslookup DOMINIO_FRONTEND`.
2. Cargue de manera segura `fullchain.pem` y `privkey.pem` en una carpeta local `certs/` del taller (no en GitHub). La clave y el certificado deben corresponder al dominio y estar vigentes.
3. Cree el Secret TLS:

```bash
kubectl create secret tls frontend-tls -n ecored \
  --cert=certs/fullchain.pem --key=certs/privkey.pem \
  --dry-run=client -o yaml | kubectl apply -f -
```

4. Edite `k8s/services-lb-resolved.yaml`. Solo en el Service `ecored-frontend`, agregue las siguientes anotaciones bajo `metadata.annotations`, conservando las demás:

```yaml
    service.beta.kubernetes.io/oci-load-balancer-ssl-ports: "443"
    service.beta.kubernetes.io/oci-load-balancer-tls-secret: "frontend-tls"
    service.beta.kubernetes.io/oci-load-balancer-backend-protocol: "HTTP"
```

5. En `spec.ports` del frontend, después del puerto HTTP existente, agregue (respete la indentación de la lista):

```yaml
  - name: https
    port: 443
    targetPort: http
```

6. Aplique y compruebe:

```bash
kubectl apply -f k8s/services-lb-resolved.yaml
kubectl get svc ecored-frontend -n ecored
```

Desde el navegador abra `https://DOMINIO_FRONTEND`. El certificado debe ser aceptado sin advertencias. Si cambia la IP, actualice DNS e inventario. Puede retirar el puerto 80 del manifiesto tras verificar HTTPS, si no se requiere HTTP. No realice login hasta configurar el Gateway.

**Ruta B: alternativa si no se dispone de certificado.** El acceso HTTP público solo demuestra conectividad del frontend. Para demostrar autenticación sin exponer credenciales, se puede ejecutar localmente la misma imagen de frontend en Docker, ligada a `127.0.0.1:8088`, apuntando al Gateway HTTPS en 3.7, y usar `http://localhost:8088` como origen autorizado. Esta ruta no demuestra frontend público autenticado y debe registrarse como limitación; coordine con el docente la aceptación de la evidencia. No habilite login desde el HTTP público.

En ambos casos, configure el origen exacto elegido (sin `/` final):

```bash
source config/runtime.env
read -r -p 'Origen frontend (https://dominio o http://localhost:8088): ' FRONTEND_ORIGIN
printf 'FRONTEND_ORIGIN=%s\n' "$FRONTEND_ORIGIN" >> config/runtime.env
sed -i \
  -e "s|^DJANGO_ALLOWED_HOSTS=.*|DJANGO_ALLOWED_HOSTS=ecored-companies,localhost,127.0.0.1,${COMPANIES_LB_IP}|" \
  -e "s|^CORS_ALLOWED_ORIGINS=.*|CORS_ALLOWED_ORIGINS=${FRONTEND_ORIGIN}|" \
  config/companies-config.env
kubectl create configmap companies-config -n ecored \
  --from-env-file=config/companies-config.env --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/ecored-companies -n ecored
kubectl rollout status deployment/ecored-companies -n ecored --timeout=5m
```

No use `DJANGO_ALLOWED_HOSTS=*`. Si una solicitud devuelve 400, revise el Host que efectivamente recibe Django. En Firebase Console → **Authentication → Settings → Authorized Domains**, agregue el dominio elegido (sin esquema, puerto ni ruta); para ruta B, `localhost` si aún no está autorizado.

<a id="3-4"></a>
### 3.4. Crear el NSG de OCI API Gateway

Abra **Networking → Virtual Cloud Networks → VCN del taller → Network Security Groups** y cree `ecored-api-gateway-nsg` si no existe. Copie el OCID. Las reglas se preparan desde el JSON adaptado del semestre anterior:

```bash
source config/infra.env
source config/network.env
read -r -p 'OCID NSG API Gateway: ' API_GATEWAY_NSG_OCID
printf 'API_GATEWAY_NSG_OCID=%s\n' "$API_GATEWAY_NSG_OCID" >> config/runtime.env
sed "s|__PRIVATE_LB_SUBNET_CIDR__|$PRIVATE_LB_SUBNET_CIDR|g" \
  oci/gateway-nsg.template.json > oci/gateway-nsg-resolved.json
jq . oci/gateway-nsg-resolved.json
```

| Dirección | Origen / destino | Puerto TCP |
|---|---|---:|
| Entrada | Internet | 443 |
| Salida | Subred privada de LB | 8001 |
| Salida | Subred privada de LB | 8002 |
| Salida | Internet (consulta de JWKS) | 443 |

Son reglas stateful: la respuesta de conexiones permitidas no requiere duplicar reglas inversas. Confirme que el NSG corresponde a la VCN correcta. Si está nuevo y sin reglas, aplique **una sola vez**:

```bash
oci network nsg rules add --nsg-id "$API_GATEWAY_NSG_OCID" \
  --security-rules file://oci/gateway-nsg-resolved.json
oci network nsg rules list --nsg-id "$API_GATEWAY_NSG_OCID" --all --output table
```

Si el NSG ya tiene reglas, compare y agregue solo las que falten mediante **Security Rules → Add Rules** en OCI. No duplique reglas. Verifique la ruta de la subred pública al Internet Gateway y que Security Lists/NSG no permitan acceso externo a los puertos internos. El NSG se asociará expresamente al Gateway en 3.5.

<a id="3-5"></a>
### 3.5. Crear el API Gateway público

En OCI seleccione **Developer Services → API Management → Gateways → Create Gateway**. Complete:

| Campo | Valor |
|---|---|
| Name | `ecored-api-gateway` |
| Type | Public |
| Compartment | El del Taller 1 |
| VCN | VCN del Taller 1 |
| Subnet | Subred pública regional del inventario |
| Network Security Groups | `ecored-api-gateway-nsg` |
| Certificate | Certificado predeterminado de OCI para el hostname generado |

Seleccione **Create**. Si el recurso ya existe, valide VCN, subred y NSG antes de reutilizarlo. No cree uno adicional. Espere estado Active y copie su OCID. Verifique:

```bash
source config/infra.env
source config/runtime.env
read -r -p 'OCID API Gateway: ' GATEWAY_OCID
oci api-gateway gateway get --gateway-id "$GATEWAY_OCID" \
  --query 'data.{name:"display-name",state:"lifecycle-state",hostname:hostname,subnet:"subnet-id",nsg:"network-security-group-ids"}'
GATEWAY_HOST=$(oci api-gateway gateway get --gateway-id "$GATEWAY_OCID" --query 'data.hostname' --raw-output)
printf 'GATEWAY_OCID=%s\nGATEWAY_HOST=%s\n' "$GATEWAY_OCID" "$GATEWAY_HOST" >> config/runtime.env
```

Compruebe que el hostname no esté vacío y que la asociación al NSG sea correcta. Aún no hay rutas de aplicación; eso se configura a continuación.

<a id="3-6"></a>
### 3.6. Configurar las rutas y autenticación Firebase

La plantilla `oci/api-deployment.template.json` conserva el contrato del taller del semestre anterior. Las rutas de colección permiten GET y POST; las de detalle, GET. No se habilitan PUT o DELETE si las imágenes no implementan esas operaciones.

| Ruta pública relativa a `/ecored` | Backend privado | Métodos |
|---|---|---|
| `/api/companies` | Companies :8001 | GET, POST |
| `/api/companies/{companyId}` | Companies :8001 | GET |
| `/api/materials` | Materials :8002 | GET, POST |
| `/api/materials/{materialId}` | Materials :8002 | GET |

La plantilla incluye Remote JWKS de Firebase, `issuer`, `audience`, claim `sub`, encabezados `X-User-Id` y `X-User-Email` con `OVERWRITE`, y CORS. Para la prueba use un usuario Firebase con correo (la transformación de email requiere ese claim). En producción se debe evaluar validaciones adicionales de Firebase y revocación de tokens.

```bash
source config/infra.env
source config/runtime.env
FIREBASE_PROJECT_ID=$(grep '^VITE_FIREBASE_PROJECT_ID=' config/frontend-config.env | cut -d= -f2-)
printf 'Proyecto Firebase: %s\nOrigen: %s\n' "$FIREBASE_PROJECT_ID" "$FRONTEND_ORIGIN"
sed -e "s|__FIREBASE_PROJECT_ID__|$FIREBASE_PROJECT_ID|g" \
    -e "s|__FRONTEND_ORIGIN__|$FRONTEND_ORIGIN|g" \
    -e "s|__COMPANIES_LB_IP__|$COMPANIES_LB_IP|g" \
    -e "s|__MATERIALS_LB_IP__|$MATERIALS_LB_IP|g" \
    oci/api-deployment.template.json > oci/api-deployment-resolved.json
jq empty oci/api-deployment-resolved.json
if grep -nE '__[A-Z_]+__|REEMPLAZAR' oci/api-deployment-resolved.json; then
  echo 'ERROR: corrija marcadores'
else
  jq . oci/api-deployment-resolved.json
fi
```

Revise el JSON generado antes de crear el deployment. En especial, verifique el Project ID (sin el prefijo de URL), origen exacto, IP y rutas. Los símbolos `${request.path[...]}` y `${request.auth[...]}` son expresiones del Gateway, no marcadores a sustituir.

Liste deployments existentes para evitar duplicar el prefijo:

```bash
oci api-gateway deployment list --compartment-id "$COMPARTMENT_OCID" \
  --gateway-id "$GATEWAY_OCID" --all --output table
```

Si no existe un deployment con prefijo `/ecored`, créelo:

```bash
oci api-gateway deployment create --compartment-id "$COMPARTMENT_OCID" \
  --gateway-id "$GATEWAY_OCID" --display-name ecored-api-v1 \
  --path-prefix /ecored --specification file://oci/api-deployment-resolved.json \
  --wait-for-state ACTIVE --max-wait-seconds 600 \
  --query 'data.id' --raw-output
```

Copie el OCID retornado. Si ya existe el deployment de este taller, actualice su especificación en vez de crear otro:

```bash
# Solo para actualizar un deployment existente, del mismo equipo:
oci api-gateway deployment update --deployment-id OCID_DEPLOYMENT_EXISTENTE \
  --specification file://oci/api-deployment-resolved.json --force \
  --wait-for-state ACTIVE --max-wait-seconds 600
```

Consulte el deployment y su endpoint:

```bash
read -r -p 'OCID del deployment ecored-api-v1: ' API_DEPLOYMENT_OCID
oci api-gateway deployment get --deployment-id "$API_DEPLOYMENT_OCID" \
  --query 'data.{name:"display-name",state:"lifecycle-state",endpoint:endpoint}'
API_ENDPOINT=$(oci api-gateway deployment get --deployment-id "$API_DEPLOYMENT_OCID" --query 'data.endpoint' --raw-output)
API_BASE_URL="${API_ENDPOINT%/}/api"
printf 'API_DEPLOYMENT_OCID=%s\nAPI_BASE_URL=%s\n' "$API_DEPLOYMENT_OCID" "$API_BASE_URL" >> config/runtime.env
printf 'API: %s\n' "$API_BASE_URL"
```

El endpoint debe tener la forma `https://HOST_API_GATEWAY/ecored` y la base de API debe terminar en `/ecored/api`. Si el campo no está disponible, copie el endpoint de la consola. No duplique `/ecored` ni `/api`.

Primera prueba sin credenciales:

```bash
curl -i "$API_BASE_URL/companies"
curl -i "$API_BASE_URL/materials"
```

Resultado esperado: HTTP 401. Esto demuestra rechazo de solicitudes anónimas, pero no demuestra aún que los backends sean alcanzables. Si obtiene 404, revise prefijo y ruta. Si obtiene 200, detenga la publicación y corrija la autenticación.

**Evidencia 6:** Gateway y deployment Active, rutas configuradas y rechazo 401 sin token.

<a id="3-7"></a>
### 3.7. Actualizar el frontend

El frontend de EcoRed ya genera `runtime-config.js` al iniciar Nginx. No necesita recompilar React para cambiar el API Gateway.

```bash
source config/runtime.env
sed -i "s|^VITE_API_URL=.*|VITE_API_URL=$API_BASE_URL|" config/frontend-config.env
kubectl create configmap frontend-config -n ecored \
  --from-env-file=config/frontend-config.env --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/ecored-frontend -n ecored
kubectl rollout status deployment/ecored-frontend -n ecored --timeout=5m
```

**Ruta A:** abra el dominio HTTPS y compruebe `runtime-config.js`:

```bash
curl -fsS "$FRONTEND_ORIGIN/runtime-config.js"
```

Compruebe que `VITE_API_URL` es la base del Gateway. En Firebase, confirme el dominio autorizado y que la API key web corresponda al Project ID. Esta configuración web es pública; nunca copie credenciales administrativas de Firebase al frontend.

**Ruta B:** compruebe la configuración pública de Nginx mediante la IP sin iniciar sesión. En el equipo local (Docker Desktop), cree un archivo `frontend-local.env` con las mismas variables públicas del `frontend-config.env` actualizado. Use la imagen propia de Docker Hub compatible y que soporta runtime config:

```bash
# Ejecutar localmente, no en Cloud Shell. Reemplazar por imagen propia.
docker run --rm -d --name ecored-frontend-test \
  -p 127.0.0.1:8088:80 --env-file frontend-local.env MI_USUARIO/ecored-frontend:1.0
```

Si usa PowerShell, escriba el comando en una sola línea o adapte la continuación. Abra `http://localhost:8088`. El navegador llamará a API Gateway mediante HTTPS y el origen CORS debe ser `http://localhost:8088`. Al terminar, `docker stop ecored-frontend-test`. No confunda esta verificación alternativa con un frontend público HTTPS.

<a id="3-8"></a>
### 3.8. Verificar seguridad, autenticación y persistencia

Use la ruta segura escogida en 3.3 y un usuario Firebase de prueba. No muestre contraseñas ni tokens durante la grabación.

1. Abra EcoRed y autentíquese. En las herramientas de desarrollador del navegador (Network), compruebe que las peticiones apuntan a `https://HOST_API_GATEWAY/ecored/api`, no a las IP privadas ni al gateway Node.js anterior. No expanda el encabezado Authorization en pantalla.
2. Cree una empresa de prueba con un nombre identificable. Consulte la colección `companies` en MongoDB Atlas y compruebe que aparece el registro.
3. Registre un material asociado a esa empresa. Consulte la tabla `materials` de Oracle Autonomous Database (Database Actions o cliente utilizado anteriormente) y compruebe el registro. Respete la estructura real y no borre datos existentes.
4. Refresque el navegador y compruebe que ambos registros permanecen disponibles.
5. Inicie sesión con un segundo usuario de prueba y compruebe que no puede acceder a la empresa del primero ni registrar un material en una empresa ajena. Si el frontend no ofrece esa operación, use las pruebas REST del taller previo, adaptadas al Gateway. Registre el código real de rechazo según el contrato de la aplicación.
6. Desde una red externa a OCI, verifique que no puede consumir directamente las IP privadas de los microservicios. Revise que las reglas no permitan 8001/8002 desde Internet. No interprete esta prueba como aislamiento completo entre Pods del clúster.

Para comprobar CORS desde Cloud Shell, use el origen configurado:

```bash
source config/runtime.env
curl -i -X OPTIONS "$API_BASE_URL/companies" \
  -H "Origin: $FRONTEND_ORIGIN" \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: authorization,content-type'
```

La respuesta debe autorizar el origen y método configurados. Pruebe también con un origen no autorizado; no debe recibir permiso CORS para dicho origen. CORS es una política del navegador, no un control de acceso para clientes no web.

| Prueba | Resultado esperado |
|---|---|
| Sin token / token inválido | HTTP 401 |
| Token válido | Consulta exitosa |
| Crear empresa | Persistencia MongoDB |
| Crear material | Persistencia Oracle |
| Segundo usuario | Acceso ajeno rechazado o datos ajenos no visibles |
| Solicitud con `X-User-Id` falsificado (prueba REST autorizada) | El Gateway sobrescribe el valor; no expone datos de otro usuario |
| Acceso directo desde Internet a microservicios | No accesible |

Para la última prueba REST de suplantación, reutilice un ID token de prueba vigente del taller previo y ejecute fuera de grabación (no imprima el token):

```bash
read -r -s -p 'ID token de prueba: ' ID_TOKEN; echo
read -r -p 'UID de otro usuario de prueba: ' OTHER_UID
umask 077
BASELINE=$(mktemp)
FORGED=$(mktemp)
curl -fsS -H "Authorization: Bearer $ID_TOKEN" \
  "$API_BASE_URL/companies" -o "$BASELINE"
curl -fsS -H "Authorization: Bearer $ID_TOKEN" \
  -H "X-User-Id: $OTHER_UID" "$API_BASE_URL/companies" -o "$FORGED"
# Comparar sin imprimir el contenido; use datos ficticios y no modifique registros entre consultas.
if diff -q <(jq -S . "$BASELINE") <(jq -S . "$FORGED") >/dev/null; then
  echo 'Listados equivalentes: comprobar que corresponden al usuario autenticado.'
else
  echo 'Listados diferentes: revisar identidad y orden de los registros.'
fi
rm -f "$BASELINE" "$FORGED"
unset ID_TOKEN OTHER_UID BASELINE FORGED
```

La comparación del contenido con y sin encabezado falso, no solo el código HTTP, permite verificar que se conserva la identidad del token. Documente resultados con datos ficticios.

**Evidencia 7:** frontend, autenticación, empresa y material persistidos, rechazo sin token y aislamiento entre usuarios. Si utilizó ruta B, identifique expresamente la limitación de HTTPS público.

<a id="3-9"></a>
### 3.9. Guardar los datos para el Taller 3 y diagnosticar errores

```bash
kubectl get nodes -o wide
kubectl get deployments,pods,services -n ecored -o wide
kubectl get endpointslices -n ecored -o wide
kubectl get events -n ecored --sort-by=.lastTimestamp | tail -n 20
```

Conserve `config/infra.env`, `config/network.env`, `config/runtime.env`, las configuraciones privadas y los manifiestos localmente. El Taller 3 utilizará los mismos nombres de Deployment, namespace, requests CPU y URL de Gateway. En el repositorio solo publique las plantillas sin credenciales y evidencias redactadas. Si modifica TLS o un Service, mantenga el manifiesto efectivo en una ubicación privada para no revertir por error el cambio.

| Problema | Comprobación inicial |
|---|---|
| ImagePullBackOff | Ruta, tag, OCIR, Secret, arquitectura CPU y salida al registro |
| CrashLoopBackOff | `kubectl logs POD -n ecored --previous --tail=50`; variables y conexión a bases |
| Pods no Ready | `kubectl describe pod POD -n ecored`; probes, recursos y dependencias |
| EXTERNAL-IP pending | Eventos del Service, cuotas, IAM, subred y NSG |
| Backend no saludable | NodePort, endpoints, NSG de ambos nodos y rutas |
| 400 en Companies | Host recibido y `DJANGO_ALLOWED_HOSTS` |
| 401 con token válido | Vigencia, issuer, audience, JWKS y reloj |
| 502/504 | IP del backend, salud del LB, reglas de entrada/salida y aplicación |
| CORS | Origen exacto, método, encabezados y respuesta a OPTIONS |
| Login Firebase falla | Dominio autorizado, API key, proyecto y HTTPS válido |
| Datos no persisten | NAT/ACL, credenciales, descriptor TLS y logs del microservicio |

**Estado esperado:** dos nodos Ready, tres Deployments con dos réplicas, tres Load Balancers, Gateway activo y pruebas de negocio exitosas. HPA, PDB, pruebas de carga, eliminación de Pods, drenado y rollback corresponden al Taller 3. No elimine el clúster ni bases compartidas. Mantenga los recursos facturables únicamente con autorización del docente; si es necesario liberar capacidad, coordine la recreación de balanceadores y Gateway y actualice las IP, DNS y configuración correspondiente antes de continuar.

[↑ Volver a la tabla de contenido](#inicio)

---

<a id="entregables"></a>
## Entregables y criterios de evaluación

1. **PDF:** evidencias 1 a 7, numeradas según el apartado del taller, con una explicación breve de qué se comprueba. Incluya resultados reales, dificultades y cómo las resolvió. No adjunte `.env` privados, kubeconfig, certificados con clave privada, contraseñas, tokens ni URI con credenciales.
2. **Video corto con cámara encendida y pantalla compartida:** evidencie la ejecución de los apartados operacionales. Puede grabar un video integral o varios videos cortos por apartado. Incluya enlaces con permisos de visualización en el PDF. Evite tiempos de espera innecesarios.

| Criterio | Ponderación | Nota máxima |
|---|---:|---:|
| Reutilización de OKE, imágenes OCIR y preparación de red/NSG | 15 % | 0,75 |
| ConfigMaps, Secrets y tres Deployments con dos réplicas | 20 % | 1,00 |
| Services, DNS interno, Load Balancers y backends saludables | 20 % | 1,00 |
| API Gateway, Firebase, CORS y configuración del frontend | 20 % | 1,00 |
| Pruebas funcionales, persistencia y seguridad | 15 % | 0,75 |
| Claridad de evidencias y explicación técnica en videos | 10 % | 0,50 |
| **Total** | **100 %** | **5,00** |

No basta con capturas de recursos creados: se debe demostrar que funcionan. Los resultados no alcanzados deben quedar identificados y explicados; no presente pruebas simuladas como reales. El docente debe preparar o autorizar el mecanismo de certificado HTTPS y los permisos de IAM antes de la sesión.

<a id="referencias"></a>
## Referencias

- [Taller 1 de la ruta actual](https://github.com/adanbeltran/Labs/blob/main/Lab%20K8K/01-EcoRed-Creacion-Cluster-OKE.md).
- [EcoRed Taller 06 del semestre anterior: guía y plantillas de referencia](https://github.com/adanbeltran/ecored-oci-cloud-native/tree/main/talleres-ecored-cloud-native/taller-06).
- Oracle. [Quick Create de OKE](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcreatingclusterusingoke_topic-Using_the_Console_to_create_a_Quick_Cluster_with_Default_Settings.htm).
- Oracle. [Configuración de Load Balancers y NSG](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengconfiguringloadbalancersnetworkloadbalancers-subtopic.htm).
- Oracle. [Load Balancers para Services de OKE y terminación TLS](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcreatingloadbalancers-subtopic.htm).
- Oracle. [Anotaciones de Load Balancers](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcreatingloadbalancer_topic-Summaryofannotations.htm).
- Oracle. [Creación del API Gateway](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycreatinggateway.htm) y [deployment](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycreatingdeployment.htm).
- Oracle. [Validación de JWT](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewayusingjwttokens.htm) y [variables de contexto](https://docs.oracle.com/en-us/iaas/Content/APIGateway/Tasks/apigatewaycontextvariables.htm).
- Firebase. [Verificar ID tokens](https://firebase.google.com/docs/auth/admin/verify-id-tokens).
- Kubernetes. [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [Services](https://kubernetes.io/docs/concepts/services-networking/service/), [probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) y [Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).
- [The Twelve-Factor App](https://12factor.net/).

Los manifiestos se adaptaron del taller anterior y se contrastaron con documentación oficial; no se ha ejecutado el laboratorio en una tenancy OCI real. Las figuras son esquemas conceptuales, no capturas de la consola. Nombres, cuotas, permisos, configuración CNI, compatibilidad de imágenes y certificados deben verificarse con los recursos de cada estudiante.

[↑ Volver a la tabla de contenido](#inicio)
