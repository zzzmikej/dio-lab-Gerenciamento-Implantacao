# 🛠️ Módulo de Ferramentas de Gerenciamento e Implantação

Este repositório contém meu resumo do módulo de Ferramentas de Gerenciamento e Implantação, desenvolvido durante o laboratório da DIO, apresentando as principais **ferramentas para implantar e gerenciar recursos no Azure**, desde o uso do portal até práticas avançadas de **Infraestrutura como Código (IaC)**.

---

## Ferramentas para Interagir com o Azure
- **Azure Portal**: interface gráfica baseada em navegador.  
- **Azure Cloud Shell**: ambiente interativo acessível pelo navegador, com suporte à CLI e PowerShell.  
- **Azure PowerShell**: módulo para automação e gerenciamento de recursos.  
- **Azure CLI**: ferramenta de linha de comando multiplataforma para gerenciar serviços Azure.  

---

## Azure Arc
Extensão do Azure para **ambientes locais, multinuvem e de borda**.  
Principais benefícios:  
- Gestão centralizada com o **ARM (Azure Resource Manager)**.  
- Adoção de **práticas nativas de nuvem** em ambientes híbridos.  
- Segurança e conformidade unificadas.  
- Suporte a **RBAC (Controle de Acesso Baseado em Função)**.  

---

## Azure Resource Manager (ARM)
Camada de gerenciamento que **cria, atualiza e exclui recursos** na assinatura do Azure.  
- Oferece **um painel único de gerenciamento**.  
- Controla requisições de forma centralizada.  
- Suporta **Infraestrutura como Código (IaC)**, garantindo:  
  - Consistência na implantação.  
  - Configuração em escala.  
  - Provisionamento rápido de ambientes.  

### Modelos ARM
Os modelos ARM são arquivos **JSON** usados para descrever a infraestrutura no Azure.  
Características principais:  
- **Sintaxe declarativa** (define o estado desejado).  
- **Resultados repetíveis**.  
- **Orquestração integrada**.  
- **Arquivos modulares e reutilizáveis**.  
- **Validação nativa** antes da implantação.  
- **Exportação de código** direto do Azure Portal.  

---

## Azure Bicep
Alternativa simplificada aos modelos ARM, com sintaxe mais amigável.  
- Exclusivo para o **Azure**.  
- Compila para modelos ARM.  
- Facilita a escrita e manutenção da infraestrutura como código.  

---

## Links de Referência
- [Visão geral do Azure Portal](https://learn.microsoft.com/azure/azure-portal/azure-portal-overview)  
- [Documentação do Azure PowerShell](https://learn.microsoft.com/powershell/azure/new-azureps-module-az?view=azps-11.5.0)  
- [Azure CLI - Documentação](https://learn.microsoft.com/cli/azure/)  
- [Azure Arc - Documentação](https://learn.microsoft.com/azure/azure-arc/overview)  
- [Azure Resource Manager (ARM)](https://learn.microsoft.com/azure/azure-resource-manager/management/overview)  
- [Azure Bicep - Documentação](https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview)  

---