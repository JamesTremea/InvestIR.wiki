# CdU001 - Inserir Informações Iniciais da Carteira  

**Resumo**: Este caso de uso tem como objetivo inserir as informações iniciais da carteira do Usuário.  

**Tipo**: Concreto  
 
**Ator**:  
 - *Primário*: Usuário    

**Condições Preliminares**:  
 - Usuário devidamente registrado e logado no sistema.  
 
## Fluxo Principal de Eventos:  

* P1. O ator seleciona a opção Informações da Carteira.  
* P2. O sistema Exibe uma janela informativa alertando que a carteira do Usuário está vazia e pergunta se ele deseja incluir suas informações.  
* P3. O ator clica no botão Sim.  
* P4. O sistema exibe a janela de inserção de dados da carteira e posiciona o cursor no 1º campo (Data de referência).  
* P5. O ator insere a data a que se referem as informações que ele irá inserir.  
* P6. O sistema solicita a inserção dos dados de crédito acumulados.  
* P7. O ator insere os valores acumulados de crédito de IRRF, Prejuízos em operações Normais, Daytrade e FII.  
* P8. O sistema salva as informações inseridas e solicita a inserção das informações dos ativos em carteira.  
* P9. O ator insere o tipo, nome, quantidade e preço médio de todos os ativos que estavam na carteira do Usuário na data de referência, citada no passo P5, e clica em Salvar.  
* P10. O sistema salva as informações e o caso de uso se encerra.  
   
## Fluxos Alternativos:  

A1. Não há crédito a registrar:  
* A1.1 No passo P7, o ator não informa algum dos valores de crédito.  
* A1.2 O sistema registra o campo com valor R$0,00 e o caaso de uso retorna a partir do passo P8.  

A2. Não há Ativos a cadastrar na carteira:  
* A2.1 No passo P9, o ator deixa os campos de inserção de ativos em branco e clica em Salvar.  
* A2.2 O sistema salva a carteira sem nenhum ativo cadastrado e o caso de uso se encerra.  

## Fluxos de Exceção:  

E1. Data de referência inválida:  
* E1.1 No passo P5, o ator insere data posterior à atual.  
* E1.2 O sistema alerta o ator de que a data inserida não pode ser posterior à atual e posiciona o cursor sobre o campo da data, realçando o mesmo com uma borda na cor vermelha [(RNG022)](./regras_mensagens/#rng022).  

