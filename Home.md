# Networking VPC Endpoints — Acceso privado a S3 y DynamoDB sin salir a internet

## Objetivo

Configurar los dos tipos de VPC Endpoints — **Gateway Endpoint** (para S3) e **Interface Endpoint** (para otro servicio, usando SSM como ejemplo representativo) — desde una subred **completamente privada, sin NAT Gateway ni Internet Gateway**, y comprobar que el acceso a servicios AWS funciona igualmente, sin que el tráfico salga nunca de la red de AWS.

## Por qué esto importa: el problema que resuelven los VPC Endpoints

Por defecto, una instancia en una subred privada que necesita hablar con S3 o DynamoDB tiene que salir a internet a través de un **NAT Gateway** — aunque el destino (S3) sea propiedad de AWS, el tráfico sale de la VPC, atraviesa la red pública de internet (aunque sea dentro de la infraestructura de AWS) y paga el coste de procesamiento de datos del NAT Gateway. Los VPC Endpoints eliminan esa necesidad: el tráfico va directo desde la subred privada al servicio AWS, **sin pasar por el NAT Gateway, sin necesidad de IP pública, y sin coste de procesamiento de datos** (en el caso de Gateway Endpoints, que además son gratuitos).

## Gateway Endpoint vs Interface Endpoint — la distinción central de esta práctica

| | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Mecanismo | Entrada en la tabla de rutas apuntando a un *prefix list* de AWS | ENI (tarjeta de red) con IP privada dentro de la subred |
| Servicios soportados | Solo **S3** y **DynamoDB** | La gran mayoría de servicios AWS (SSM, EC2, Lambda, Secrets Manager, etc.) |
| Coste | **Gratis** | Coste por hora + coste por GB procesado |
| Cómo se referencia | Automático vía rutas — el nombre DNS del servicio no cambia | Requiere DNS privado habilitado para que el nombre estándar del servicio resuelva a la IP privada del endpoint |
| Resolución típica en troubleshooting | Revisar tabla de rutas | Revisar Security Group del endpoint + DNS privado |

**Por qué S3/DynamoDB tienen un mecanismo distinto al resto:** son los dos servicios más antiguos y de mayor volumen de tráfico de AWS; el modelo de Gateway Endpoint (basado en rutas) es más eficiente a gran escala que crear una ENI por VPC, pero técnicamente más limitado — de ahí que el resto de servicios (añadidos después) usen el modelo de Interface Endpoint, más flexible pero con coste asociado.

## Arquitectura de la práctica

```
VPC (sin Internet Gateway, sin NAT Gateway)
 └── Subred privada
       ├── Instancia (sin IP pública, sin salida a internet)
       ├── Gateway Endpoint → S3 (ruta en la tabla de rutas)
       └── Interface Endpoint → SSM (ENI con IP privada + DNS privado)
```

## Paso 1: Plantilla CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Practica 5 - VPC: VPC Endpoints - Gateway (S3) e Interface (SSM), sin salida a internet.

Resources:

  Practica5Vpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.60.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: 'Practica5-VPC'

  ## Subred COMPLETAMENTE privada - sin ruta a internet de ningun tipo
  PrivateSubnet:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.60.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: 'Practica5-Subnet-Privada'

  PrivateRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref Practica5Vpc
      Tags:
        - Key: Name
          Value: 'Practica5-RouteTable-Privada'
        # Notese: NO hay ninguna ruta 0.0.0.0/0 - no hay IGW ni NAT Gateway en esta VPC

  PrivateSubnetRouteAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PrivateSubnet
      RouteTableId: !Ref PrivateRouteTable

  ## ============================================
  ## GATEWAY ENDPOINT: S3
  ## ============================================
  S3GatewayEndpoint:
    Type: 'AWS::EC2::VPCEndpoint'
    Properties:
      VpcId: !Ref Practica5Vpc
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.s3'
      VpcEndpointType: 'Gateway'
      RouteTableIds:
        - !Ref PrivateRouteTable
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: '*'
            Action:
              - 's3:GetObject'
              - 's3:PutObject'
              - 's3:ListBucket'
            Resource:
              - !Sub 'arn:aws:s3:::practica5-endpoint-test-*'
              - !Sub 'arn:aws:s3:::practica5-endpoint-test-*/*'

  ## ============================================
  ## INTERFACE ENDPOINTS: SSM (necesarios 3 para que Session Manager funcione sin internet)
  ## ============================================
  EndpointSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Permite HTTPS desde la VPC hacia los Interface Endpoints'
      VpcId: !Ref Practica5Vpc
      SecurityGroupIngress:
        - IpProtocol: 'tcp'
          FromPort: 443
          ToPort: 443
          CidrIp: '10.60.0.0/16'

  SsmEndpoint:
    Type: 'AWS::EC2::VPCEndpoint'
    Properties:
      VpcId: !Ref Practica5Vpc
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssm'
      VpcEndpointType: 'Interface'
      SubnetIds:
        - !Ref PrivateSubnet
      SecurityGroupIds:
        - !GetAtt EndpointSecurityGroup.GroupId
      PrivateDnsEnabled: true

  SsmMessagesEndpoint:
    Type: 'AWS::EC2::VPCEndpoint'
    Properties:
      VpcId: !Ref Practica5Vpc
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssmmessages'
      VpcEndpointType: 'Interface'
      SubnetIds:
        - !Ref PrivateSubnet
      SecurityGroupIds:
        - !GetAtt EndpointSecurityGroup.GroupId
      PrivateDnsEnabled: true

  Ec2MessagesEndpoint:
    Type: 'AWS::EC2::VPCEndpoint'
    Properties:
      VpcId: !Ref Practica5Vpc
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ec2messages'
      VpcEndpointType: 'Interface'
      SubnetIds:
        - !Ref PrivateSubnet
      SecurityGroupIds:
        - !GetAtt EndpointSecurityGroup.GroupId
      PrivateDnsEnabled: true

  ## ============================================
  ## Instancia SIN IP publica, SIN NAT, SIN acceso a internet
  ## ============================================
  InstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'Practica5-Instance-Role'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: 'ec2.amazonaws.com'
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore'
        - 'arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess'

  InstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles:
        - !Ref InstanceRole

  PrivateInstanceSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'SG para instancia privada - sin reglas de entrada'
      VpcId: !Ref Practica5Vpc

  PrivateInstance:
    Type: 'AWS::EC2::Instance'
    DependsOn:
      - SsmEndpoint
      - SsmMessagesEndpoint
      - Ec2MessagesEndpoint
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref PrivateSubnet
      SecurityGroupIds:
        - !GetAtt PrivateInstanceSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Practica5-Instancia-Privada'

Outputs:
  PrivateInstanceId:
    Value: !Ref PrivateInstance
  VpcId:
    Value: !Ref Practica5Vpc
```

**Puntos clave de la plantilla:**

- **No hay Internet Gateway en toda la plantilla** — es intencional y es el punto central de la práctica: esta instancia no tiene absolutamente ninguna vía hacia internet, ni siquiera indirecta. Si los endpoints no funcionaran, la instancia estaría completamente aislada.
- **`RouteTableIds` en el Gateway Endpoint de S3** — así es como funciona mecánicamente: CloudFormation (y AWS por debajo) añade automáticamente una entrada en la tabla de rutas indicada, apuntando el tráfico destinado a los rangos IP de S3 hacia el endpoint, sin gestionar esa ruta manualmente.
- **Tres Interface Endpoints para SSM** (`ssm`, `ssmmessages`, `ec2messages`) — Session Manager necesita los tres para funcionar completamente sin internet; es un detalle que sorprende a quien prueba esto por primera vez y solo crea el endpoint de `ssm`, preguntándose por qué la sesión no conecta.
- **`PrivateDnsEnabled: true`** — sin esto, habría que usar el nombre DNS específico del endpoint (algo como `vpce-xxxx.ssm.eu-west-1.vpce.amazonaws.com`) en vez del nombre estándar del servicio; con DNS privado activado, el SDK/CLI de AWS dentro de la instancia resuelve automáticamente `ssm.eu-west-1.amazonaws.com` hacia la IP privada del endpoint, sin ningún cambio de configuración en la instancia.
- **`DependsOn` en la instancia** — asegura que los tres Interface Endpoints existan antes de lanzar la instancia; si la instancia arrancara antes, el agente SSM no tendría forma de registrarse y la sesión de Session Manager nunca funcionaría.

## Paso 2: Desplegar

```bash
aws cloudformation deploy --template-file practica5-vpc-endpoints.yaml --stack-name Practica5-VPC --capabilities CAPABILITY_NAMED_IAM --region eu-west-1
```

⏱️ Espera unos minutos extra para que los Interface Endpoints terminen de aprovisionar sus ENIs antes de intentar conectarse.

## Paso 3: Crea un bucket S3 de prueba (fuera del stack, para simplicidad)

```bash
BUCKET_NAME="practica5-endpoint-test-$(date +%s)"
aws s3 mb s3://$BUCKET_NAME --region eu-west-1

echo "Contenido de prueba desde VPC Endpoint" > prueba.txt
aws s3 cp prueba.txt s3://$BUCKET_NAME/prueba.txt

echo "Bucket creado: $BUCKET_NAME"
```

## Paso 4: Conéctate a la instancia — sin internet, vía Interface Endpoint de SSM

```bash
INSTANCE_ID=$(aws cloudformation describe-stacks --stack-name Practica5-VPC --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='PrivateInstanceId'].OutputValue" --output text)

aws ssm start-session --target $INSTANCE_ID --region eu-west-1
```

**El hecho de que esta conexión funcione ya demuestra el Interface Endpoint en acción** — esta instancia no tiene IP pública ni ruta 0.0.0.0/0 de ningún tipo; Session Manager solo puede llegar a ella a través de los tres Interface Endpoints de SSM desplegados.

## Paso 5: Confirma que la instancia NO tiene salida a internet

Dentro de la instancia:

```bash
curl -s --max-time 5 https://www.google.com
echo "Codigo de salida: $?"
```

Debería fallar con timeout (`curl: (28) Connection timed out`) — confirmando que no hay absolutamente ninguna ruta hacia internet general, ni siquiera hacia un dominio tan común como google.com.

## Paso 6: Prueba el acceso a S3 vía Gateway Endpoint — el ejercicio central

```bash
aws s3 ls s3://<BUCKET_NAME>/ --region eu-west-1
aws s3 cp s3://<BUCKET_NAME>/prueba.txt /tmp/descargado.txt --region eu-west-1
cat /tmp/descargado.txt
```

Esto **debería funcionar perfectamente**, a pesar de que en el Paso 5 se confirmó que no hay salida general a internet. El tráfico hacia S3 nunca sale de la red de AWS — va directamente desde la subred privada, a través del Gateway Endpoint, hasta el servicio S3.

## Paso 7: Verifica la ruta que hace esto posible

Sal de la sesión (`exit`) y desde la terminal local:

```bash
ROUTE_TABLE_ID=$(aws cloudformation describe-stack-resources --stack-name Practica5-VPC --region eu-west-1 --query "StackResources[?LogicalResourceId=='PrivateRouteTable'].PhysicalResourceId" --output text)

aws ec2 describe-route-tables --route-table-ids $ROUTE_TABLE_ID --region eu-west-1 --query "RouteTables[0].Routes"
```

Aparecerá una entrada con un `DestinationPrefixListId` (en vez de un CIDR tradicional como `0.0.0.0/0`) apuntando al `S3GatewayEndpoint` — este *prefix list* es una lista gestionada por AWS con todos los rangos IP de S3 en esa región, que se actualiza automáticamente sin necesidad de mantenerla manualmente.

## Paso 8: Verifica la resolución DNS del Interface Endpoint

Vuelve a conectarte a la instancia:

```bash
aws ssm start-session --target $INSTANCE_ID --region eu-west-1
```

```bash
nslookup ssm.eu-west-1.amazonaws.com
```

Debería verse que resuelve a una **IP privada** (rango `10.60.x.x`), no a una IP pública de AWS — esto confirma el `PrivateDnsEnabled: true` funcionando: el nombre estándar del servicio se resuelve automáticamente hacia el Interface Endpoint dentro de la VPC, de forma completamente transparente para cualquier aplicación o SDK que use ese nombre estándar.

## Paso 9: Limpieza

```bash
# Vacia y borra el bucket de prueba (no esta en el stack)
aws s3 rm s3://<BUCKET_NAME> --recursive
aws s3 rb s3://<BUCKET_NAME>

# Borra el stack
aws cloudformation delete-stack --stack-name Practica5-VPC --region eu-west-1
aws cloudformation describe-stacks --stack-name Practica5-VPC --region eu-west-1
```