
**Título do Projeto:** Sistema de Conciliação Bancária Automatizado                       
**Nome do Estudante:** Isabela Lenert              
**Curso:** Engenharia de Software  
**Data de Entrega:**  

---

**Resumo**  
Este documento descreve o desenvolvimento de um sistema de conciliação bancária em Python, capaz de comparar extratos financeiros em 2 formators de arquivo (PDF e CSV). O projeto inclui uma interface gráfica para mapeamento flexível de colunas, algoritmos de comparação baseados em data, valor, ID e descrição, e geração de relatórios de divergências. Destina-se a otimizar processos contábeis e financeiros, reduzindo erros manuais.  

---

### **1. Introdução**  
**Contexto:** A conciliação bancária é um processo crítico na gestão financeira de empresas, envolvendo a comparação de transações registradas em sistemas internos (como ERPs) com os extratos fornecidos por bancos. Atualmente, essa tarefa é realizada manualmente na maioria das organizações, consumindo tempo e sendo suscetível a erros humanos. Com o aumento do volume de transações digitais (PIX, TEDs, boletos automatizados), surge a necessidade de soluções que automatizem essa conciliação, garantindo precisão e eficiência operacional.
**Justificativa:** Automatizar essa tarefa com uma ferramenta adaptável a diferentes formatos de planilhas agrega eficiência e confiabilidade, alinhando-se às demandas da Engenharia de Software por soluções escaláveis. Ou seja, Este projeto é relevante para o campo da engenharia de software por:

* Otimização de processos: Automatizar tarefas repetitivas e propensas a falhas, seguindo princípios de automação e qualidade de software.
* Aplicação de técnicas avançadas: Uso de algoritmos de pareamento de dados (fuzzy matching, tolerância a variações) e tratamento de grandes volumes de informações.
* Escalabilidade: A solução pode ser adaptada para diferentes instituições financeiras ou sistemas contábeis, demonstrando flexibilidade arquitetural.
* Redução de custos: Diminui a necessidade de intervenção manual, liberando recursos para atividades estratégicas.  

***
             
**Objetivos:**  
- **Principal:** 
Desenvolver um sistema que realize a conciliação bancária automática entre extratos bancários e registros internos.
- **Secundários:** 
1. Permitir mapeamento flexível de colunas (suporte a múltiplos formatos de arquivo).
2. Gerar relatórios detalhados de transações conciliadas, pendentes e divergentes.
3. Oferecer sugestões de ajustes para discrepâncias não resolvidas automaticamente.
4. Garantir integração simples com sistemas existentes (via APIs ou arquivos padrão como CSV/Excel). 

---

### **2. Descrição do Projeto**  
**Tema do Projeto:** Ferramenta de conciliação bancária com suporte a formatos variados de planilhas.  
**Detalhes do Tema**:  
O projeto consiste no desenvolvimento de uma **ferramenta de software** que automatiza o processo de conciliação bancária, comparando transações financeiras registradas em sistemas internos (como ERPs) com extratos bancários. O produto será capaz de:  
- **Processar múltiplos formatos de arquivos** (CSV, Excel, OFX, JSON).  
- **Mapear colunas dinamicamente** (através de uma interface intuitiva).  
- **Realizar pareamento inteligente** usando combinações de dados (ID único, data, valor, descrição).  
- **Gerar relatórios de divergências** e sugerir ajustes contábeis.  

**Público-Alvo**:  
- Departamentos financeiros de pequenas e médias empresas.  
- Contadores e escritórios de contabilidade.  
- Desenvolvedores de sistemas de gestão financeira.  

### **Problemas a Resolver**  
1. **Tempo Excessivo em Conciliação Manual**  
   - Atualmente, a conciliação demanda horas de trabalho humano para cruzar transações.  

2. **Erros Humanos**  
   - Digitação incorreta, esquecimento de lançamentos ou dupla contagem.  

3. **Falta de Padronização entre Bancos**  
   - Diferentes instituições usam formatos e nomenclaturas distintas em seus extratos.  

4. **Dificuldade em Identificar Transações Pendentes**  
   - Cheques não compensados, depósitos em processamento ou tarifas não registradas.  

5. **Auditoria Ineficiente**  
   - Falta de histórico estruturado para justificar diferenças.  

### **Limitações**  
O projeto **não abordará**:  
1. **Conciliação de Cartões de Crédito**  
   - Foca apenas em contas correntes e movimentações bancárias tradicionais.  

2. **Integração Direta com Todos os Bancos**  
   - Dependerá de arquivos exportados manualmente (não usará APIs bancárias em versão inicial).  

3. **Transações em Moeda Estrangeira**  
   - Assume que todos os valores estão na moeda local (ex.: BRL).  

4. **Sistemas Legados sem Exportação de Dados**  
   - Requer que o usuário possa extrair dados em formatos compatíveis (CSV, Excel, etc.).  

5. **Conciliação entre Múltiplas Contas Simultâneas**  
   - Versão inicial focará em conciliar **um extrato bancário × um sistema interno** por vez.  

**Observação**: Essas limitações podem ser revistas em versões futuras, conforme feedback dos usuários e recursos disponíveis.  

---

### **3. Especificação Técnica**  
#### **3.1. Requisitos de Software**   

#### **Requisitos Funcionais (RF)**  
- **RF01 – Upload de Arquivos**  
  - O sistema deve permitir o upload de exatamente 2 arquivos por conciliação (extrato bancário + sistema interno).  
  - Formatos suportados: CSV (delimitado por vírgula/ponto-e-vírgula) e PDF (apenas texto extraível).  

- **RF02 – Mapeamento de Colunas**  
  - O usuário deve poder selecionar manualmente quais colunas correspondem a: Data, Valor, Descrição e ID Único.  

- **RF03 – Padronização de Dados**  
  - Conversão automática de:  
    - Datas para formato `YYYY-MM-DD`.  
    - Valores monetários para numérico (ex.: `R$ 1.000,50` → `1000.50`).  

- **RF04 – Conciliação Automática**  
  - Pareamento prioritário por **ID Único** (se disponível).  
  - Caso contrário, usar combinação de **Data (±1 dia) + Valor (±0.01) + Descrição (similaridade > 80%)**.  

- **RF05 – Tolerância a Variações**  
  - Aceitar pequenas divergências em datas, valores e descrições (com ajustes configuráveis).  

- **RF06 – Relatório de Conciliação**  
  - Gerar relatório com:  
    - Transações conciliadas.  
    - Pendentes (apenas em um dos arquivos).  
    - Divergências (valores/descrições inconsistentes).  

- **RF07 – Exportação de Resultados**  
  - Permitir download do relatório em CSV, Excel ou PDF.  

- **RF08 – Sugestões de Ajuste**  
  - Identificar transações faltantes e sugerir lançamentos (ex.: tarifa não registrada).  

- **RF09 – Validação de Estrutura**  
  - Rejeitar arquivos que:  
    - Não contenham colunas obrigatórias (Data e Valor).  
    - Estejam corrompidos ou tenham extensão inválida.  

- **RF10 – Pré-visualização de Dados**  
  - Exibir as primeiras 5 linhas do arquivo após upload para confirmação do usuário.  

- **RF11 – Suporte a Codificação**  
  - Aceitar arquivos CSV em UTF-8 ou ISO-8859-1 (Latin-1).  

---

#### **Requisitos Não-Funcionais (RNF)**  
- **RNF01 – Performance**  
  - Processar até 10.000 transações em menos de 30 segundos.  

- **RNF02 – Segurança**  
  - Criptografar dados sensíveis em trânsito (HTTPS) e em repouso.  

- **RNF03 – Usabilidade**  
  - Interface intuitiva com:  
    - Upload via arrastar-e-soltar.  
    - Mensagens claras de erro/sucesso.  

- **RNF04 – Compatibilidade**  
  - Funcionar nos navegadores Chrome, Firefox e Edge (versões recentes).  

- **RNF05 – Escalabilidade**  
  - Arquitetura modular para futura integração com APIs bancárias.  

- **RNF06 – Tratamento de PDF**  
  - Usar bibliotecas como `PyPDF2` para extrair texto de PDFs, com alertas para arquivos não OCRizados.  

- **RNF07 – Limite de Tamanho**  
  - Rejeitar arquivos maiores que 10MB.  

- **RNF08 – Logs de Processamento**  
  - Registrar tentativas de upload e erros para auditoria.  

---

**Diagrama de Casos de Uso:**  
![](https://cdn-0.plantuml.com/plantuml/png/NOz1IWD144NtVOfozW7DP3KB2KPn9OYI0nGzbKn1JxTKLuCW7aPSv00UOIvcDwEjcMNnt__KsqP5qJGwSw43ZGIM93b2lmf97NioZWuA6a3uE2ZqB6ILWpTeDGZiOve-X0DWX1H9Z2av-gCZQ9uvAeq8FS4kUCkESJfDdm5kqDjImmRU39IYnPWB-ztbLGSx5A4Z2ZmwzEm6Z4sPB-42NdVmW2-4alTTyd_WUW6s7TozaasASlxARw5T53OTt9Da-eaSwlGbND6DUJUckC9gTJr_zVzQdrrjlUQgANn5eOEcIeATlVkiOKfQDmhs8mXZzgr8MuSBSii74lBJAMFSarS-i9tPBVa-ZUuR) 

#### **3.2. Considerações de Design**  

**Visão Inicial da Arquitetura:**

* Frontend: Aplicação web (React/Vue.js) para upload e visualização de dados.
* Backend: API REST (Python/Node.js) para processamento e conciliação.
* Banco de Dados: SQLite (para pequenos volumes) ou PostgreSQL (escalável).
* Armazenamento: Temporário (arquivos processados são descartados após análise).

**Padrões de Arquitetura**

_MVC (Model-View-Controller)_
* Model: Lógica de conciliação (Python Pandas ou Node.js + xlsx).
* View: Interface do usuário (React).
* Controller: API que gerencia requisições (FastAPI/Express.js).

_Microserviços (Futuro)_

Separação entre:
* Serviço de upload/mapeamento.
* Serviço de conciliação.
* Serviço de relatórios.

**Modelos C4:**

1. Contexto
![deepseek_mermaid_20250515_a99b9a](https://github.com/user-attachments/assets/6737fe60-2db1-498f-9305-fdd4ae28192c)

2. Contêineres
![deepseek_mermaid_20250515_6b2e45](https://github.com/user-attachments/assets/e150f792-3874-4564-9855-a8ed4c5b865f)

3. Componentes
![deepseek_mermaid_20250515_041716](https://github.com/user-attachments/assets/abed4946-52b2-4b1a-ae63-a623d7327dec)


#### **3.3. Stack Tecnológica**  
- **Linguagens:** Python.  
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
