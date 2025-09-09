# Criação de Máquinas Virtuais no Azure

Este guia apresenta o processo completo para criar e configurar Máquinas Virtuais (VMs) no Microsoft Azure, incluindo opções para Conjuntos de Dimensionamento de Máquinas Virtuais (VMSS).

## Pré-requisitos

- Conta ativa do Microsoft Azure
- Acesso ao Portal do Azure
- Permissões adequadas para criar recursos

## 1. Acessando os Serviços do Azure

### 1.1 Navegação no Portal

1. Acesse o [Portal do Azure](https://portal.azure.com)
2. No menu lateral esquerdo, clique em **"Todos os serviços"**
3. Na categoria **Computação**, localize e selecione **"Máquinas virtuais"**

> **Nota Visual**: O serviço "Máquinas virtuais" aparecerá destacado na interface

## 2. Acessando a Infraestrutura de Computação

### 2.1 Navegação Alternativa

1. No menu lateral, navegue até **"Infraestrutura"**
2. Clique em **"Máquinas virtuais"** para visualizar VMs existentes ou criar novas

> **Dica**: VMs são ideais para cargas de trabalho leves, ambiente de testes ou quando necessário personalizações profundas. Para tráfego crescente, considere migrar para VMSS (Virtual Machine Scale Sets).

## 3. Iniciando a Criação de uma Nova VM

### 3.1 Processo de Criação

1. Na tela principal de **Máquinas virtuais**, clique no botão **"Criar"**
2. No menu suspenso, selecione **"Máquina virtual"**

> **Status**: Se esta for sua primeira VM, a interface mostrará "sem instâncias"

## 4. Configuração Básica da Máquina Virtual

### 4.1 Informações do Projeto

Complete os seguintes campos na aba **Básico**:

| Campo                 | Valor Sugerido       | Descrição                          |
| --------------------- | -------------------- | ---------------------------------- |
| **Assinatura**        | Azure subscription 1 | Assinatura onde a VM será criada   |
| **Grupo de recursos** | VMTeste              | Criar novo ou selecionar existente |

### 4.2 Detalhes da Instância

| Campo          | Valor Sugerido              | Descrição                             |
| -------------- | --------------------------- | ------------------------------------- |
| **Nome da VM** | VMTestes                    | Nome identificador da máquina virtual |
| **Região**     | (Africa) South Africa North | Localização geográfica do datacenter  |

### 4.3 Opções de Disponibilidade

1. **Opções de disponibilidade**: Selecione *"Zona de disponibilidade"*
2. **Zona específica**: Escolha *"Zona auto-selecionada"*

### 4.4 Finalização da Configuração Básica

Após preencher todos os campos, você pode:
- Clicar em **"Avançar: Discos"** para configurações adicionais
- Clicar em **"Revisar + criar"** para validação final

## 5. Configuração de VMSS (Virtual Machine Scale Sets)

### 5.1 Quando Usar VMSS

Os Conjuntos de Dimensionamento são recomendados quando:
- Expectativa de crescimento de tráfego
- Necessidade de alta disponibilidade
- Dimensionamento automático baseado em métricas

### 5.2 Configuração do VMSS

Na aba **Revisar + criar**, verifique as seguintes configurações:

#### Informações do Projeto
- **Assinatura**: Azure subscription 1
- **Grupo de recursos**: (novo) VMTeste
- **Nome do VMSS**: VMTestes
- **Região**: East US

#### Configurações de Orquestração
- **Modo de orquestração**: Flexível
- **Zona de disponibilidade**: Nenhum

#### Especificações da Máquina
- **Imagem**: Ubuntu Server 24.04 LTS – Gen2
- **Tamanho**: Standard D2s v3 (2 vCPUs, 8 GiB memória)

#### Configurações de Dimensionamento
- **Modo de dimensionamento**: Atualizar manualmente a capacidade
- **Contagem de instâncias**: 1

## Próximos Passos

Após completar a configuração, o Azure iniciará o processo de provisionamento da VM ou VMSS. O tempo de criação varia de 3 a 10 minutos, dependendo das especificações escolhidas.

## Recursos Adicionais

- [Documentação oficial do Azure VMs](https://docs.microsoft.com/azure/virtual-machines/)
- [Guia de dimensionamento de VMs](https://docs.microsoft.com/azure/virtual-machine-scale-sets/)
- [Calculadora de preços do Azure](https://azure.microsoft.com/pricing/calculator/)

---

> **Importante**: Sempre monitore os custos associados aos recursos criados. VMs em execução geram cobrança contínua.
