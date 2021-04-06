## Histórico de versões

Data | Versão | Descrição | Autor 
:---: | :----:| :--------: | -----
05/04/2021 | 1.0.0 | Adicionando artefatos do documento de visão | Lucas Azael

## Sumário 

1. Introdução 
 * 1.1 Propósito
 * 1.2 Escopo
 * 1.3 Visão Geral

2. Posicionamento
 * 2.1 Oportunidade de Negócio
 * 2.2 Descrição do Problema
 * 2.3 Instrução de Posição do Produto

3. Descrições da parte interessada e dos Usuários
 * 3.1 Resumo dos Usuários
 * 3.2 Ambiente do Usuário
 * 3.3 Perfis dos Envolvidos
 * 3.4 Perfis dos Usuários
 * 3.5 Principais Necessidades dos Usuários ou dos Envolvidos
 * 3.6 Alternativas e Concorrência

4. Visão Geral do Produto

5. Recursos do Produto

6. Restrições
 * 6.1 Restrições de Design
 * 6.2 Restrições de Implementação
 * 6.3 Restrições de Segurança
 * 6.4 Restrições de Uso


***

### 1. Introdução

**1.1 Propósito**

O documento tem como objetivo fazer uma ampla apresentação sobre o sistema de Aluguel de Roupas, a fim de que se torne claro a proposta, funcionalidades, características e sua utilidade.

**1.2 Escopo**

Este documento aborda os pontos fundamentais para a elaboração, concepção e implantação de um sistema de controle e gerenciamento de alugueis de roupa, sapatos e acessórios a fim de que os stackholders que não possuem conhecimento dos termos técnicos possam compreender claramente todos esses processos.

**1.3 Visão Geral**
O presente documento define o problema a ser resolvido. Trazendo a descrição do problema, uma visão geral do produto, a descrição dos envolvidos e também dos usuários, também fazendo uma breve descrição dos recursos do sistema e  as restrições de design, restrições operacionais e regulamentares.


***
### 2. Posicionamento

**2.1 Oportunidade de negócio**

Controlar e gerir um negócio de aluguel de roupas para casamentos é uma tarefa árdua e complexo, devido ao fato de não só envolver de alugar as roupas e saberem quais estão alugadas e quais não. Os problemas encontrados são muito maiores pelas especificações de cada peça de roupa ou acessório, ter o controle manual de qual estão alugadas, quais não e quais estão em manutenção e também quais estão em confecção. Também encontra-se problema ao gerir as datas de entrega das peças e com as parcerias de desconto. 

Nosso sistema visa tornar o gerenciamento e controle mais ágil e fácil, tornando o mais visível para todos os envolvidos o status de cada peça de roupa, tendo também a possibilidade de gerar relatórios onde será possível visualizar as vendas, datas de entrega e também os descontos obtidos pelos clientes.

**2.2 Descrição do problema**

**O problema de** | **controlar o aluguel de peças de roupas**
:------------ | :------------------------------------- |
**Afeta** | O tempo que se gasta para fazer os levantamentos da loja
**Cujo impacto é** |  Perca de tempo de trabalho, e perca de dinheiro e controle
**Uma boa solução seria** | Um sistema que automatize todo o processo de aluguel

**2.3 Instrução de posição do Produto**
**Para** | **Loja de aluguel de roupas para casamento**
:------- | :----------------------------------------- |
**Que** | Precisa automatizar o controle de aluguel |
**Produto** | É um sistema |
**Que** | Faz o gerenciamento e o controle dos alugueis das peças de roupas| 

***
### **3. Descrição das partes interessada e dos usuários**

Nome | Descrição | Responsabilidade  
:---: | :----:| :--------: 
Equipe de Desenvolvimento; | Estudante da disciplina de Analise e projeto de sistemas <br /> da Universidade estadual da Paraíba | Desenvolvimento, Testes, Documentação e implementação <br /> |
Cliente | Dona da loja de aluguel de roupas | Esclarecer todos os requisitos e validar o sistema

**3.1 Resumo dos usuários** 

 Nome | Descrição |  
:---: | :----:|
Administradora | Pessoa que tem total acesso ao sistema afim de obter os dados da loja
Gerente | Pessoa que faz a gerencia da loja e está em contato direto com a administração
Funcionários | Pessoa que usa o sistema para inserir as peças de roupas alugadas, desconto e fechamento do aluguel

**3.2 Ambiente do Usuário** 

O sistema rodará em uma máquina local do cliente 

**3.3 Perfis dos envolvidos**

3.3.1 Equipe de Desenvolvimento

Representante | Lucas Azael |  
:--- | :----:|
**Descrição** | Desenvolvedor |
**Tipo** | Estudante de APS na UEPB |
**Responsabilidade** | Desenvolvimento, teste, implementação e documentação |
**Critérios de sucesso** | Entregar o sistema no tempo acordado |
**Envolvimento** | Alto |

3.3.2 Cliente 

**Representante** | **Clara** |  
:--- | :----:|
**Descrição** | Dona da loja de aluguel de roupas |
**Tipo** | Cliente que idealizou o sistema |
**Responsabilidade** | Estabelecer requisitos e validar o sistema |
**Critérios de sucesso** | Conseguir passar os requisitos de forma que fique compreensível |
**Envolvimento** | Alto |

**3.4 Perfis dos usuários**

3.4.1 Administrador 

**Representante** | **Clara** |  
:--- | :----:|
**Descrição** | Pessoa que visa obter todos os dados da sua loja |
**Tipo** | Usuário que tem o interesse em coletar as informações  |
**Responsabilidade** | Levantar os relatórios |
**Critérios de sucesso** | Conseguir ter acesso aos relatórios gerados pelo sistema |
**Envolvimento** | Alto |

3.4.2 Gerente

**Representante** | **Gerente** |  
:--- | :----:|
**Descrição** | Gerente da loja de aluguel de roupas |
**Tipo** | Usuário que gerencia toda a parte de alugueis |
**Responsabilidade** | Acompanhar no sistema os relatórios |
**Critérios de sucesso** | Fazer o acompanhamento no sistema dos relatórios |
**Envolvimento** | Alto |
**Problemas/Criticas** | Usuário pode não ter um contato diário com a máquina, necessitando também um treinamento |

3.4.3 Funcionários

**Representante** | **Funcionários** |  
:--- | :----:|
**Descrição** | Funcionário que atende o cliente e usa o sistema para o aluguel |
**Tipo** | Usuário que terá contato direto com o sistema |
**Responsabilidade** | Alimentar no sistema os alugueis |
**Critérios de sucesso** | Conseguir alimentar o sistema com os alugueis de forma correta |
**Envolvimento** | Alto |
**Problemas/Criticas** | Usuário pode não ter um contato diário com a máquina, necessitando também um treinamento |

**3.6 Alternativas e concorrência**

3.6.1 ACTLoc

![ACT LOC](https://actloc.com.br/img/screens/tablet/1.png)

O sistema da ACTLOC é um sistema de gesta para os diversos tipos de locadoras no geral 

***

### **4. Visão Geral do Produto**

O sistema de aluguel de roupas irá oferecer para a loja um total controle e gerenciamento dos seus alugueis. Contando com um sistema de organização e categorização das peças de roupa, emitindo relatórios de acompanhamento e verificações dos alugueis. Possibilitando assim para os funcionários focarem na venda do serviço e não no controle, assim como o gerente terá os dados com uma uma melhor visualização para gerir a loja da maneira mais eficaz. E para o dono da loja terá todo o controle em suas mãos podendo verificar falhas ou atrasos nas vendas, status das peças e também os dados de seus clientes facilitando um contato.

***
  
### **5. Recursos do Produto**

O sistema ira oferecer os seguintes recursos:

* Gerenciar os aluguéis: Verificar a disponibilidade da peça; Definir o prazo do aluguel; Acompanhar status da peça; Verificar se houve atraso e o tempo de atraso.
* Emissão de relatório de lucros. 
* Emissão de relatórios de peças mais e menos alugadas.
* Cobrança de multa caso exista atraso.
* Verificação de de descontos com serviços de lojas parceiras e a aplicação desses descontos.
* Níveis de acessos para cada tipo de usuários, exibindo o que é necessário para cada tipo de usuário.
* Categorização das peças de roupas, tornando mais fácil encontrar cada peça de roupa
* Emissão de nota fiscal 
* Cadastro dos clientes e seus respectivos serviços adquiridos 

***

### **6. Restrições do produto**

**6.1 Restrição de design** 

Uma interface simples e também bem definida, onde possibilite uma boa experiência para o usuário, não gerando nenhuma dificuldade para o uso do produto.

**6.2 Restrições de implementação** 

Ainda não foi definido uma restrição de implementação 

**6.3 Restrições de segurança** 

Sigilo com os dados dos usuários cadastrados e também com os dados de vendas, lucros e descontos de lojas parceiras para que não ocorram fraudes.

**6.4 Restrições de uso** 

Para o uso é necessário que a máquina seja ideal para suportar o sistema e que tenha conexão com a internet devido a conexão com o banco dados e também com o fisco para emitir as notas fiscais.