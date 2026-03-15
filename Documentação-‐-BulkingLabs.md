# Projeto de Aplicativo de Acompanhamento Alimentar Gamificado (BulkingLab)

Alunos: Carlos Eduardo Marinho, Gabriel Henrique Morais Sousa, Paulo Victor, Lavinnya Fernandes Soares

**1\. Introdução**

O projeto **BulkingLab** consiste no desenvolvimento de um aplicativo mobile voltado para o acompanhamento alimentar com elementos de **gamificação**. O objetivo principal da aplicação é auxiliar usuários a monitorar sua alimentação diária, acompanhar metas nutricionais e manter constância em seus hábitos alimentares por meio de um sistema de pontuação e ranking.

A proposta do aplicativo surge da necessidade de tornar o controle alimentar mais **interativo, motivador e acessível**, utilizando recursos de tecnologia e mecânicas de jogo para incentivar a disciplina alimentar.

Diferentemente de aplicativos tradicionais de dieta, o BulkingLab busca criar um ambiente social e competitivo saudável entre usuários, permitindo a formação de **grupos de amigos**, nos quais os participantes podem acompanhar seus desempenhos alimentares ao longo do tempo.

# **2\. Objetivo do Projeto**

## **2.1 Objetivo Geral**

Desenvolver um aplicativo mobile capaz de registrar refeições, calcular indicadores nutricionais e incentivar hábitos alimentares saudáveis por meio de um sistema gamificado de pontuação e ranking entre usuários.

## **2.2 Objetivos Específicos**

* Permitir o cadastro de usuários com informações corporais e objetivos nutricionais.  
* Registrar refeições consumidas ao longo do dia.  
* Calcular automaticamente calorias e macronutrientes.  
* Avaliar a qualidade alimentar por meio de um sistema de pontuação.  
* Criar rankings semanais entre usuários.  
* Permitir acompanhamento da evolução alimentar ao longo do tempo.

---

# **3\. Requisitos do Sistema**

## **3.1 Requisitos Funcionais**

**RF01 – Cadastro de Usuário**  
O sistema deve permitir o cadastro de usuários informando nome, idade, peso, altura, sexo, nível de atividade física e objetivo (emagrecer, manter peso ou ganhar massa).

**RF02 – Autenticação**  
O sistema deve permitir login, logout e recuperação de senha.

**RF03 – Registro de Alimentos**  
O usuário poderá registrar alimentos consumidos informando nome do alimento, quantidade, horário e tipo de refeição.

**RF04 – Registro com Foto**  
O sistema deve permitir que o usuário registre uma foto da refeição consumida.

**RF05 – Banco de Alimentos**  
O sistema deve possuir um banco nutricional contendo calorias, proteínas, carboidratos e gorduras.

**RF06 – Cálculo de Calorias**  
O sistema deve calcular automaticamente calorias consumidas com base no alimento e na quantidade registrada.

**RF07 – Pontuação Alimentar**  
O sistema deve avaliar cada refeição considerando calorias, qualidade nutricional e equilíbrio de macronutrientes.

**RF08 – Ranking de Usuários**  
O sistema deve gerar um ranking semanal baseado na pontuação alimentar acumulada.

**RF09 – Acompanhamento de Evolução**  
O sistema deve permitir o acompanhamento da evolução do peso, calorias consumidas e pontuação alimentar.

**RF10 – Histórico Alimentar**  
O sistema deve armazenar histórico de refeições contendo alimentos registrados, calorias e fotos associadas.

---

## **3.2 Requisitos Não Funcionais**

**RNF01 – Desempenho**  
O sistema deve responder às ações do usuário em até 3 segundos.

**RNF02 – Segurança**  
As senhas dos usuários devem ser armazenadas utilizando criptografia e os dados devem ser protegidos.

**RNF03 – Armazenamento de Imagens**  
Fotos das refeições devem ser armazenadas em servidor ou serviço de nuvem.

**RNF04 – Compatibilidade**  
O aplicativo deve funcionar em dispositivos Android com diferentes tamanhos de tela.

**RNF05 – Usabilidade**  
O aplicativo deve possuir interface simples, intuitiva e de fácil navegação.

# **4\. Cálculo da Meta Calórica**

Para determinar a necessidade energética do usuário, o sistema utilizará a **Taxa Metabólica Basal (TMB)** baseada na fórmula de Harris-Benedict.

Homens:

TMB \= 88.36 \+ (13.4 × peso) \+ (4.8 × altura) − (5.7 × idade)

Mulheres:

TMB \= 447.6 \+ (9.2 × peso) \+ (3.1 × altura) − (4.3 × idade)

Após o cálculo da TMB, o valor será multiplicado pelo nível de atividade física do usuário para estimar o gasto energético diário. Posteriormente, esse valor será ajustado conforme o objetivo definido pelo usuário:

* Emagrecimento  
* Manutenção do peso  
* Ganho de massa muscular

# **5\. Sistema de Pontuação Alimentar**

O sistema de pontuação tem como objetivo avaliar a qualidade da alimentação registrada pelo usuário.

Cada refeição poderá gerar **até 25 pontos**, distribuídos entre três critérios principais:

**1\. Adequação calórica (até 10 pontos)**  
Avalia se a refeição está dentro da meta energética esperada.

**2\. Qualidade nutricional (até 10 pontos)**  
Alimentos naturais e nutricionalmente equilibrados recebem maior pontuação.

**3\. Equilíbrio de macronutrientes (até 5 pontos)**  
Avalia a proporção entre carboidratos, proteínas e gorduras.

# 

# **6\. Pontuação Diária**

A pontuação diária será obtida pela soma das pontuações de todas as refeições registradas.

Exemplo:

Café da manhã: 22 pontos  
Almoço: 24 pontos  
Jantar: 20 pontos  
Lanche: 5 pontos

Pontuação diária total:

**71 pontos**

O limite máximo diário será de **100 pontos**.

# **7\. Sistema de Ranking**

O ranking do aplicativo será organizado **semanalmente** e estruturado dentro de **grupos de amigos**.

Cada grupo possuirá seu próprio ranking, incentivando competição saudável entre os participantes.

A pontuação será calculada pela soma dos pontos diários ao longo da semana.

Exemplo:

80 \+ 75 \+ 90 \+ 60 \+ 85 \+ 70 \+ 65 \= **525 pontos**

Os usuários serão ordenados no ranking de acordo com a maior pontuação semanal.

# **8\. Justiça do Ranking**

Para garantir equilíbrio entre participantes, o ranking será baseado na **meta individual de cada usuário**, e não em uma dieta padronizada.

Dessa forma, usuários com objetivos diferentes (emagrecer, manter peso ou ganhar massa) poderão competir de maneira justa.

Caso um usuário não registre refeições em determinado dia, ele não será penalizado, apenas deixará de acumular pontos naquele período.

O sistema também poderá oferecer **pontos extras**, como:

* bônus por constância (mínimo de 5 dias de registro semanal)  
* bônus por conquista de metas individuais

# **9\. Definição do Banco Alimentar**

Para a primeira versão do aplicativo (MVP), será utilizada uma **lista estática de alimentos** dentro do próprio aplicativo.

Cada alimento conterá as seguintes informações nutricionais:

* calorias (kcal)  
* proteínas (g)  
* carboidratos (g)  
* gorduras (g)

A unidade padrão será **50 gramas por porção**, permitindo que o usuário registre múltiplas porções de acordo com a quantidade consumida.

Essa abordagem simplifica os cálculos e permite uma implementação mais rápida para a versão inicial do projeto.

# **10\. Escopo do MVP**

Para garantir a entrega de uma versão funcional do aplicativo dentro do prazo acadêmico, o **MVP (Minimum Viable Product)** contemplará as seguintes funcionalidades:

### **Tela de Boas-Vindas**

* Exibição do nome e logo do aplicativo  
* Opção de login ou criação de conta

### **Cadastro de Usuário**

* Inserção de dados pessoais  
* Definição de objetivo alimentar  
* Definição do número de refeições diárias

### **Login / Autenticação**

* Login com e-mail e senha

### **Tela Inicial (Home)**

* Visualização da pontuação diária  
* Acesso rápido ao ranking do grupo  
* Botão para registrar refeição

### **Registro de Refeição**

* Seleção de alimento da lista  
* Escolha da quantidade (múltiplos de 50g)  
* Tipo de refeição  
* Cálculo automático de calorias, macronutrientes e pontuação

### **Histórico de Refeições**

* Lista de refeições registradas  
* Exibição de calorias, macronutrientes e pontuação  
* Opção de edição ou exclusão

### **Ranking Semanal**

* Ranking entre participantes do grupo  
* Exibição da pontuação semanal

### **Evolução e Estatísticas**

* Gráficos simples de evolução de peso  
* Consumo calórico  
* Pontuação alimentar ao longo do tempo

# **11\. Considerações Finais**

O projeto **BulkingLab** propõe uma abordagem inovadora para o acompanhamento alimentar ao integrar conceitos de nutrição, tecnologia e gamificação.

A estrutura definida prioriza simplicidade de uso, motivação dos usuários e respeito à individualidade nutricional. Com isso, o aplicativo busca incentivar hábitos alimentares mais saudáveis por meio de desafios entre amigos e acompanhamento constante da alimentação.

A definição do escopo inicial (MVP) permitirá a entrega de uma versão funcional do aplicativo, possibilitando futuras melhorias e expansões do sistema.
