# Simulação de Caixa Eletrônico 
## Pega Constellation

### Objetivo do Case

Projeto fictício desenvolvido em **Pega Platform (Constellation)** com o objetivo de simular o funcionamento básico de um **Caixa Eletrônico**, aplicando conceitos de **Case Type**, **Data Pages**, **Data Transform**, validações e regras declarativas.

## **Vídeo de Demontração:**

<video src="Simulação-Caixa-Eletronico.mp4" width="640" height="360" controls></video>

## **Case Type:** CaixaEletronico

![alt text](image.png)

### **Estágio:** Entrada

![alt text](image-1.png)

### **Estágio:** Processamento

![alt text](image-2.png)

### **Estágio:** Saída

![alt text](image-3.png)

## Data Types

- Cliente
    - Nome
    - NumeroCartao
    - Senha

- CaixaEletronico
    - CaseID
    - ClienteID
    - NomeCliente
    - Data
    - Valor
    - SaldoAnterior
    - SaldoAtual
    - TipoOperacao
    - StatusTransacao

## Data Pages

#### D_ClienteSavable e Data Transform

![alt text](image-4.png)

![alt text](image-5.png)

#### D_CaixaEletrônicoSavable e Data Transform

![alt text](image-6.png)

![alt text](image-7.png)

#### D_ListaCaixaEletronico e Report Definition

**Parâmetro:** ClienteID

![alt text](image-8.png)

![alt text](image-9.png)

## Data Tranforms (Flow)

#### Calcular Operação (Pós-processamento - Step Executar Operação)

![alt text](image-10.png)

#### Set Cliente em Operação (Pré-processamento - Step Executar Operação)

![alt text](image-11.png)

#### Gerar Resumo Resultado (Pré-processamento - Step Gerar Recibo)

![alt text](image-12.png)

## Decisions When (Flow)

#### IsCadastrado (Estágio - Entrada)

![alt text](image-15.png)

#### IsAprovado (Estágio - Saída)

![alt text](image-13.png)

#### IsNegado (Estágio - Saída)

![alt text](image-14.png)

## Views (Telas)

#### Cadastrar Cliente

![alt text](image-16.png)

#### Executar Operação

![alt text](image-17.png)

#### Gerar Recibo

![alt text](image-18.png)

#### Operação Negada

![alt text](image-19.png)

## Contatos

- E-mail: [kba.2879@gmail.com](mailTo:kba.2879@gmail.com)

- Linkedin: [/katarine-albuquerque](https://www.linkedin.com/in/katarine-albuquerque/)