# Requisitos Não Funcionais


## 1. Usabilidade
 
### 1.1 (RNF001) - Intuitividade  
- A interface deve ter um padrão intuitivo, similar ao utilizado pelo Windows e outros aplicativos de uso rotineiro. Os ícones, botões e mensagens devem ser de simples compreensão.   

### 1.2 (RNF002) - Consistência  
- Os ícones, botões e mensagens devem  possuir consistência tanto de conteúdo quanto de cor e posição relativa, tornando o aprendizado do sistema rápido e fácil. Comandos semelhantes devem produzir efeitos semelhantes.   

### 1.3 (RNF003) - Visibilidade  
- Tabelas e listas que excedam a altura e/ou largura da janela deverão possuir barras de scroll lateral e/ou inferior para visualização do conteúdo não visível.  

### 1.4 (RNF012) - Internacionalização
- O sistema deverá ter versões em Português(BR) e Inglês.


## 2. - Segurança   

### 2.1 (RNF004) - Senhas e acesso    
- O sistema deve ter autenticação e autorização de acesso através de senhas armazenadas com uso de criptografia. Será usado o sistema Spring Security de autenticação.

### 2.2 (RNF005) - Acesso aos dados   
- Somente o Usuário terá acesso aos dados de sua carteira. O Administrador terá acesso apenas aos dados de contato e Login do Usuário, excetuando a senha, que somente será de conhecimento do Usuário.


## 3. Padrão de Navegação e Lay Out   

### 3.1 (RNF006) - Lay Out geral   
- O sistema deve apresentar uma interface gráfica padronizada, baseada no template StartBootstrap SB Admin 2 ou outro equivalente. A janela será dividida em 3 partes: Uma barra superior com informações do Usuário logado, botão de logout e opções de exibição da tela; um menu de navegação entre as funcionalidades e busca por palavra à esquerda ocupando, no máximo, 25% da largura da tela; e uma janela ocupando o restante da tela, onde aparecerão as informações e formulários relacionados à funcionalidade selecionada.

### 3.2 (RNF007) - Facilidade de uso 
- As funcionalidades básicas deverão ser acessíveis em um ou, no máximo, dois cliques. Funcionalidades secundárias em até três cliques. Apenas funcionalidades que envolvam acesso a arquivos e diretórios do sistema podem exigir mais de 4 cliques do Usuário.


## 4. Interfaces com Usuário 

### 4.1 (RNF008) -   
- A interface gráfica do sistema deverá ser padronizada, com possibilidade de utilização em dispositivos com telas de tamanhos variados bem como a sua orientação (Retrato ou Paisagem) sem perda de informação. Para melhor apresentação, sugere-se utilizar tela com largura mínima de 768 pixels, embora o sistema também funcione em telas menores.
Toda a inserção manual de informação por parte do Usuário se dará através de formulários específicos, com informações de preenchimento e restrições dos campos disponíveis na Ajuda do Sistema.


## 5. Suportabilidade  

### 5.1 (RNF009) - Compatibilidade 
- O Sistema deverá funcionar nos principais navegadores tais como: Mozilla(v52), Chrome(v56), Internet Explorer 8.
As versões citadas são as mínimas para compatibilidade com o Sistema.


## 6. Legal   

### 6.1 (RNF010) - Idade Mínima 
- Para poder se cadastrar no sistema, o Usuário deve ter atingido a maioridade legal, ou seja, 18 anos ou mais.

### 6.2 (RNF011) - Licenciamento    
- O Usuário não poderá, em nenhuma hipótese, copiar, alterar ou fazer engenharia reversa do sistema nem desbloquear funcionalidades do sistema que não tenham sido expressamente autorizadas.   
O Usuário se compromete a zelar pela confidencialidade de sua senha, não fornecendo a mesma para terceiros sob pena de ter sua licença de uso cancelada sem direito a reembolso ou indenização de qualquer tipo por parte do fornecedor.
O Usuário se compromete a não invadir, não tentar invadir, não facilitar nem fomentar tentativas de invasão do sistema através de quaisquer meios, bem como se compromete a acessar apenas a(s) conta(s) registradas em seu próprio nome, sob pena de de ter sua licença de uso cancelada sem direito a reembolso ou indenização de qualquer tipo por parte do fornecedor, além de estar sujeito às sanções previstas em lei para crimes cibernéticos.
O Fornecedor não se responsabiliza por quaisquer prejuízos ou danos que por ventura venham a ocorrer por descumprimento das normas aqui estabelecidas por parte do Usuário.
O Usuário que se sentir prejudicado com o produto poderá pedir ressarcimento dos valores pagos ao Fornecedor, que o fará assim que comprovado ou prejuízo alegado pelo Usuário. 
O Usuário que se sentir descontente com o produto poderá pedir ressarcimento dos valores pagos ao Fornecedor, que o fará assim que confirmada, pelo Usuário, a falta de interesse em manter seu cadastro no sistema. Uma vez indenizado o Usuário, seu cadastro será cancelado, perdendo este o acessso ao sistema. 
Em nenhuma hipótese a indenização terá valor superior ao pago pelo Usuário ao Fornecedor.

A seguinte licença se refere à interface gráfica da aplicação:
The MIT License (MIT)

Copyright (c) 2013-2017 Blackrock Digital LLC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.


## 7. Desempenho

### (RNF013) - Tempo de resposta
- O tempo de resposta de chamada a uma página não deve ser superior a 5 segundos.


## 8. Interfaces com Sistemas Externos

### (RNF014) - Comunicação e rede  
- A comunicação com o servidor do sistema se dará através da Internet, protocolo TCP/IP padrão, acesso normal através da porta de comunicação 80, com velocidade mínima de download de 1 Mbps e upload mínimo de 360 kbps.
O envio de mensagens se dará através do protocolo POP3/SMTP para o email do Usuário.


