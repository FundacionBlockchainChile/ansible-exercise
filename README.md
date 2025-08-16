# Ansible AWS Apache Lab

Este proyecto demuestra la automatización de infraestructura usando Ansible y AWS CLI para desplegar y configurar un servidor web Apache.

## Descripción

El laboratorio automatiza:
1. Creación de infraestructura en AWS usando AWS CLI
2. Configuración de Apache usando Ansible
3. Despliegue de una página web personalizada

## Prerrequisitos

- AWS CLI instalado y configurado
- Ansible instalado (`brew install ansible` en macOS)
- Cuenta AWS con permisos para:
  - Crear/administrar instancias EC2
  - Crear/administrar Security Groups
  - Crear/administrar Key Pairs

## Estructura del Proyecto

```
.
├── README.md
├── group_vars/
│   └── all.yml              # Variables globales
├── hosts.ini                # Inventario de Ansible (actualizar con tu IP)
├── setup_web.yml            # Playbook principal
└── templates/
    ├── httpd.conf.j2        # Plantilla de configuración de Apache
    └── index.html.j2        # Plantilla de página web
```

## Configuración

1. Clonar el repositorio:
```bash
git clone https://github.com/FundacionBlockchainChile/ansible-exercise.git
cd ansible-exercise
```

2. Crear un par de claves SSH para AWS:
```bash
aws ec2 create-key-pair --key-name mi-clave-ansible --query 'KeyMaterial' --output text > ~/.ssh/mi-clave-ansible.pem
chmod 400 ~/.ssh/mi-clave-ansible.pem
```

3. Crear la instancia EC2 y el Security Group:
```bash
# Crear Security Group
SG_ID=$(aws ec2 create-security-group \
  --group-name mi-sg-ansible \
  --description "Security group for Ansible exercise" \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=ansible-exercise}]' \
  --output text --query 'GroupId')

# Configurar reglas de seguridad
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0

# Crear instancia EC2
aws ec2 run-instances \
  --image-id ami-0889a44b331db0194 \
  --instance-type t2.micro \
  --key-name mi-clave-ansible \
  --security-group-ids $SG_ID \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ansible-web},{Key=Project,Value=ansible-exercise}]'
```

4. Actualizar el archivo `hosts.ini` con la IP pública de tu instancia:
```ini
[webservers]
ec2-instance ansible_host=TU_IP_PUBLICA ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/mi-clave-ansible.pem
```

## Ejecución

1. Verificar la conexión:
```bash
ansible webservers -i hosts.ini -m ping
```

2. Ejecutar el playbook:
```bash
ansible-playbook -i hosts.ini setup_web.yml
```

## Personalización

Puedes modificar las siguientes variables en `group_vars/all.yml`:
- `apache_port`: Puerto del servidor web (default: 80)
- `website_name`: Nombre del sitio web

## Limpieza

Para eliminar los recursos creados:
```bash
# Obtener ID de la instancia
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Project,Values=ansible-exercise" \
  --query 'Reservations[].Instances[].InstanceId' \
  --output text)

# Terminar la instancia
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# Esperar a que la instancia se termine
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID

# Eliminar Security Group
aws ec2 delete-security-group --group-name mi-sg-ansible

# Eliminar Key Pair
aws ec2 delete-key-pair --key-name mi-clave-ansible
rm ~/.ssh/mi-clave-ansible.pem
```

## Contribuir

Las contribuciones son bienvenidas. Por favor, abre un issue o un pull request.