# Documento de Visão  
  
## 1. Objetivo  
_O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema_  

## 2. Descrição do Problema  
 - O problema de ter dificuldade no cálculo do Imposto de Renda devido sobre as operações na Bolsa de Valores.  
 - Afeta a todos os investidores que não dispõem de uma assessoria contábil especializada em Direito Tributário.
 - O seu impacto é prejuízo financeiro por pagamento de impostos indevidos ou multas por inadimplência ou atraso no pagamento dos impostos devidos.  
 - Uma solução de sucesso seria o desenvolvimento de um sistema capaz de calcular automaticamente o valor do imposto de renda devido sobre as operações em bolsa, evitando o pagamento de tributos indevidos ou o não pagamento destes, o que pode gerar multas por inadimplência ou atraso.


## 3. Definição das Partes Interessadas  

### Cliente  

 1. **Nome**: _Usuário comum_  
   - **Descrição**: _Pequeno ou médio investidor da Bolsa de Valores que não dispõe de assessoria contábil especializada em Direito Tributário._  
   - **Responsabilidades**: _Informa ao time de desenvolvimento sobre necessidades de ajuste ou adequação das funcionalidades, fornecer informações das transações financeiras executadas em bolsa._   

 2. **Nome**: _Usuário premium_  
   - **Descrição**: _Idem ao Usuário comum, porém adquiriu o pacote premium, pago._  
   - **Responsabilidades**: _Oferece suporte financeiro e define as principais funcionalidades do sistema. Informa ao time de desenvolvimento sobre necessidades de ajuste ou adequação das funcionalidades, fornecer informações das transações financeiras executadas em bolsa._  


### Time de Desenvolvimento

 1. **Nome**: _Professor - Rodrigo Perozzo Noll_  
   - **Descrição**: _Professor da disciplina de Laboratório de Desenvolvimento de Software do Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas do primeiro semestre de 2017._  
   - **Responsabilidades**: _ será responsável pelo gerenciamento do projeto, orientando seu aluno para que esse possa executar a análise, o desenvolvimento, testes, implementação e correções do sistema_   

2. **Nome**: _Aluno - James Maurício Tremea_  
   - **Descrição**: _Aluno da disciplina de Laboratório de Desenvolvimento de Software do Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas do primeiro semestre de 2017._  
   - **Responsabilidades**: _Será responsável pela execução da análise, do desenvolvimento, testes, implementação e correções do sistema_   


## 4. Descrição do Produto  
 - Para pequenos ou médios investidores na Bolsa de Valores 
 - Que necessitam de um produto destinado ao cálculo correto e simples do imposto devido sobre suas operações financeiras  
 - O aplicativo InvestIR  
 - É um sistema de cálculo dos tributos federais sobre as operações na Bolsa de Valores  
 - Que tem como principal benefício a automatização do cálculo dos tributos, levando em consideração todas as deduções previstas na legislação tributária bem como os prejuízos históricos acumulados pelo investidor evitando, assim, o pagamento de tributos indevidos bem como multas por inadimplência.
 - Ao contrário de outros softwares, como Calc1, que é cobrado por mês em que é usado,  - Nosso produto tem apenas um custo inicial de aquisição, não sendo cobrado nada mais dos usuários._

## 5. Necessidades e Funcionalidades do Produto  

### 1. Manter informações do Usuário   
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Cadastrar Usuário  
       - Usuário realiza cadastro no sistema;
    2. Manter dados pessoais do Usuário  
       - Usuário mantém seus dados pessoais atualizados no sistema;  

### 2. Manter informações da carteira do Usuário 
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Inclusão inicial dos dados da carteira  
       - O Usuário insere  as informações de sua carteira de investimentos bem como seu saldo credor, caso exista.
    2. Inclusão de notas de corretagem manualmente 
       - O Usuário importa, automática ou manualmente, os dados das notas de corretagem das operações realizadas em bolsa.  
    3. Inclusão de notas de corretagem de forma automatizada 
       - O Usuário importa, de forma automatizada, os dados das notas de corretagem das operações realizadas em bolsa, a partir de arquivos do tipo .xls, .xlsx, XML, formato CSV ou PDF(Não é garantida a compatibilidade). Esta funcionalidade estará disponível apenas para os usuários Premium.

### 3. Calcular imposto devido  
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Calcular o imposto devido sobre as operações realizadas no mês  
       - O sistema calcula o imposto, caso exista, sobre as operações realizadas no mês, respeitando todas as regras e legislação pertinentes. 
	Esse cálculo deverá ser feito no início do mês subsequente às operações realizadas e deverá ficar disponível para pesqisa pelo usuário a qualquer tempo.  
 
### 4. Gerar DARF mensal para pagamento do IR 
 - **Benefício**: Interessante 
 - **Funcionalidades**:  
    1. Geração de DARF:
	- Caso haja imposto a pagar, calculado na funcionalidade 3.1, o sistema deve gerar, no início do mês seguinte, um DARF com as informações necessárias para a quitação dos tributos devidos, bem como a sua data de vencimento. Esta funcionalidade estará disponível apenas para os usuários Premium.  


### 5. Alertar o usuário da existência de imposto a pagar  
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Alerta de imposto devido em janela do sistema:
	- O sistema deve alertar o usuário, através de uma janela de alerta no próprio sistema, de que há imposto a pagar sobre as operações do mês anterior. 
    2. Envio de mensagem por correio eletrônico:  
       - O sistema deve enviar ao usuário um e-mail informando que há imposto a pagar sobre as operações do mês anterior. Esta funcionalidade estará disponível apenas para os usuários Premium. 

### 6. Registrar operações diversas   
 - **Benefício**: Importante 
 - **Funcionalidades**:  
    1. Registro de operações diversas realizadas na carteira  
       - O Usuário registra operações realizadas em sua carteira que não são relacionadas à compra e/ou venda de ativos, como desdobramentos, bonificações, fusões, etc...  
    2. Recálculo da carteira  
       - O Sistema atualiza os dados da carteira a partir das informações inseridas na funcionalidade 6.1

### 7. Gerar relatório anual para fins de declaração de ajuste anual do IRPF   
 - **Benefício**: Importante 
 - **Funcionalidades**:  
    1. Gerar relatório anual 
       - O sistema gera um relatório completo com todas as informações necessárias para o preenchimento da Declaração de Ajuste Anual do IRPF, separado por cada tipo de ficha a ser preenchido na declaração. Esta funcionalidade estará disponível apenas para os usuários Premium.  


## 6. Proposta de Solução Tecnológica Escolhida  
<sub> _Fornece uma declaração de alto nível sobre as tecnologias envolvidas no projeto, incluindo Hardware, Software, Rede, etc._ </sub>  
### Hardware
Computador desktop ou notebook com:
- Processador: Core i3 2.30 Ghz ou superior
- Tela de 14" ou acima com resolução a partir de 1024 x 768
- Memória RAM de 4GB 
- HD a partir de 500GB 
- Placa de vídeo integrada
- Placa de rede / wireless;  
Impressora laser ou jato de tinta

### Software
- Sistema Operacional: Windows 7 ou versões mais recentes;
- Pacote Microsoft Office 2010 ou superior
- Navegador: Chrome, Firefox ou Internet Explorer.

### Rede
- Internet: banda de transmissão da rede no mínimo, 2 Mbps para download e 500KBps para upload. 
- Navegador: utilizar o protocolo HTTP, sendo desejável que o URL do sistema esteja cadastrado como site confiável.

## 7. Restrições  
Sistema será suportado pelos navegadores Firefox, Chrome e Internet Explorer 8.

Sistema necessita da Jre 1.8 para realizar o deploy em ambiente de produção e de desenvolvimento.

O sistema necessita ter Spring Framework para funcionar.

Sistema comporta dispositivos com diferentes tamanhos de tela.

