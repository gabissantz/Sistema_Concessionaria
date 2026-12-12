<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F3A,50:1D4ED8,100:60A5FA&height=180&section=header&text=Financiamento%20de%20Ve%C3%ADculos&fontSize=44&fontColor=EFF6FF&fontAlignY=38&desc=Simulador%20de%20financiamento%20de%20carros%20e%20motos&descSize=18&descAlignY=60" alt="Financiamento de Veículos" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=3B82F6&center=true&vCenter=true&width=500&lines=Escolha+seu+ve%C3%ADculo;Simule+as+parcelas;Veja+se+foi+aprovado" alt="Texto animado" />

![C](https://img.shields.io/badge/LINGUAGEM-C-93C5FD?style=for-the-badge&logo=c&logoColor=1E3A5F&labelColor=EFF6FF)
![GCC](https://img.shields.io/badge/COMPILADOR-GCC-3B82F6?style=for-the-badge&labelColor=1E3A5F)
![Projeto](https://img.shields.io/badge/PROJETO-ACAD%C3%8AMICO-93C5FD?style=for-the-badge&labelColor=1E3A5F)

**♡ Do cadastro à análise de crédito, direto no terminal. ♡**

</div>

<img width="100%" height="3" src="https://capsule-render.vercel.app/api?type=rect&color=0:EFF6FF,50:3B82F6,100:EFF6FF&height=3" alt="" />

## 💙 Sobre o projeto

Sistema desenvolvido em **linguagem C** que simula o financiamento de carros e motos. Ele cadastra clientes, apresenta os veículos disponíveis, calcula as parcelas e informa se o financiamento foi aprovado. Ao final, mostra um relatório com os resultados.

## 🎯 Funcionalidades

| Funcionalidade | Detalhes |
|---|---|
| **Cadastro de clientes** | Nome, CPF, data de nascimento, e-mail e telefone. |
| **Faixa salarial** | Três opções de renda. |
| **Escolha do veículo** | 5 carros e 5 motos. |
| **Parcelamento** | Em 24, 36 ou 48 vezes, sem juros. |
| **Análise de crédito** | A parcela pode comprometer até 30% da renda. |
| **Sugestão de entrada** | Se negado, mostra a entrada necessária para aprovação. |
| **Relatório final** | Total de clientes, aprovados e negados. |

## 🚗 Carros disponíveis

| # | Modelo | Preço |
|:-:|---|--:|
| 1 | Fiat Palio | R$ 35.000,00 |
| 2 | Mobi Like | R$ 70.000,00 |
| 3 | Toro Volcano | R$ 180.000,00 |
| 4 | BMW 320i | R$ 320.000,00 |
| 5 | Chevrolet Onix | R$ 85.000,00 |

## 🏍️ Motos disponíveis

| # | Modelo | Preço |
|:-:|---|--:|
| 1 | Yamaha R7 70th | R$ 20.000,00 |
| 2 | Yamaha R15 ABS | R$ 34.000,00 |
| 3 | Yamaha R3 ABS Connected | R$ 60.000,00 |
| 4 | Honda Biz 125 | R$ 15.000,00 |
| 5 | Ninja 400 ABS | R$ 36.000,00 |

## 🧮 Regra de aprovação

| Opção | Faixa salarial | Renda usada no cálculo |
|:-:|---|--:|
| 1 | Até R$ 6.000 | R$ 6.000 |
| 2 | De R$ 6.000 a R$ 15.000 | R$ 12.000 |
| 3 | Acima de R$ 15.000 | R$ 25.000 |

```text
parcela        = preço / número de parcelas
limite         = renda × 30%
aprovado       = parcela <= limite
entrada mínima = preço − (limite × número de parcelas)
```

## 🚀 Como executar

Você precisa do **GCC** instalado. Salve o código como `main.c` e execute:

```bash
gcc main.c -o financiamento
./financiamento
```

> No Windows, troque `system("clear")` por `system("cls")` e execute com `financiamento.exe`.
