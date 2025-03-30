
**Título do Projeto:** Sistema de Conciliação Bancária Automatizado                       
**Nome do Estudante:** Isabela Lenert              
**Curso:** Engenharia de Software  
**Data de Entrega:**  

---

**Resumo**  
Este documento descreve o desenvolvimento de um sistema de conciliação bancária em Python, capaz de comparar extratos financeiros em diferentes formatos de planilhas Excel. O projeto inclui uma interface gráfica para mapeamento flexível de colunas, algoritmos de comparação baseados em data, valor e descrição, e geração de relatórios de divergências. Destina-se a otimizar processos contábeis e financeiros, reduzindo erros manuais.  

---

### **1. Introdução**  
**Contexto:** A conciliação bancária é um processo crítico na gestão financeira, mas frequentemente demorado e propenso a erros quando feito manualmente.  
**Justificativa:** Automatizar essa tarefa com uma ferramenta adaptável a diferentes formatos de planilhas agrega eficiência e confiabilidade, alinhando-se às demandas da Engenharia de Software por soluções escaláveis.               
**Objetivos:**  
- **Principal:** Desenvolver um sistema que identifique automaticamente discrepâncias entre extratos bancários.  
- **Secundários:** Oferecer interface intuitiva para mapeamento de colunas; gerar relatórios claros em Excel.  

---

### **2. Descrição do Projeto**  
**Tema do Projeto:** Ferramenta de conciliação bancária com suporte a formatos variados de planilhas.  
**Problemas a Resolver:**  
- Eliminar a necessidade de padronização prévia das planilhas.  
- Reduzir tempo e erros na comparação manual de transações.  
**Limitações:**  
- Não inclui integração direta com APIs bancárias (trabalha apenas com arquivos estáticos).  

---

### **3. Especificação Técnica**  
#### **3.1. Requisitos de Software**  
**Requisitos Funcionais (RF):**  
- RF01: Permitir upload de duas planilhas Excel.  
- RF02: Interface para mapeamento de colunas (data, valor, descrição).  
- RF03: Comparar transações com base nos critérios selecionados.  
- RF04: Gerar relatório em Excel com diferenças destacadas.  

**Requisitos Não-Funcionais (RNF):**  
- RNF01: Tempo de processamento inferior a 10 segundos para planilhas com até 10 mil linhas.  

**Diagrama de Casos de Uso:**  
![](https://cdn-0.plantuml.com/plantuml/png/NOz1IWD144NtVOfozW7DP3KB2KPn9OYI0nGzbKn1JxTKLuCW7aPSv00UOIvcDwEjcMNnt__KsqP5qJGwSw43ZGIM93b2lmf97NioZWuA6a3uE2ZqB6ILWpTeDGZiOve-X0DWX1H9Z2av-gCZQ9uvAeq8FS4kUCkESJfDdm5kqDjImmRU39IYnPWB-ztbLGSx5A4Z2ZmwzEm6Z4sPB-42NdVmW2-4alTTyd_WUW6s7TozaasASlxARw5T53OTt9Da-eaSwlGbND6DUJUckC9gTJr_zVzQdrrjlUQgANn5eOEcIeATlVkiOKfQDmhs8mXZzgr8MuSBSii74lBJAMFSarS-i9tPBVa-ZUuR) 

#### **3.2. Considerações de Design**  
**Visão da Arquitetura:**  
- **Componentes Principais:**  
  1. Módulo de Importação (leitura de planilhas).  
  2. Módulo de Mapeamento (interface Tkinter).  
  3. Módulo de Conciliação (algoritmo Pandas).  
  4. Módulo de Relatórios (geração de Excel).  
- **Padrão Arquitetural:** MVC (Model-View-Controller) separando lógica, interface e dados.  

#### **3.3. Stack Tecnológica**  
- **Linguagens:** Python (simplicidade e bibliotecas robustas para dados).  
- **Bibliotecas:** Pandas (processamento de dados), OpenPyXL (Excel), Tkinter (GUI).  
- **Ferramentas:** Git (controle de versão), VS Code (IDE).  

#### **3.4. Considerações de Segurança**  
- Dados sensíveis (como valores financeiros) são processados apenas localmente.  
- Planilhas são validadas para evitar injeção de código malicioso.  

---

### **4. Próximos Passos**  


  

---

### **5. Referências**  
- Documentação oficial: [Pandas](https://pandas.pydata.org/), [Tkinter](https://docs.python.org/3/library/tkinter.html).  
- Livro: "Python for Data Analysis" (Wes McKinney).  

---

### **6. Apêndices**  




--- 
