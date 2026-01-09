# 🚗 Sistema de Aluguel de Carros

Projeto em Java que simula o cálculo de aluguel de veículos, gerando uma fatura com pagamento básico, imposto e valor total.

## 📌 Funcionalidades

- Cadastro de aluguel de veículo
- Cálculo do valor por hora ou por dia
- Aplicação de imposto conforme regras brasileiras
- Geração de fatura detalhada

## 🧱 Estrutura do Projeto

```
application
└── Program

model.entities
├── Vehicle
├── CarRental
└── Invoice

model.services
├── RentalService
├── TaxService
└── BrasilTaxService
```

## 🛠️ Tecnologias Utilizadas

- Java 17+
- Programação Orientada a Objetos (POO)
- API `java.time` (LocalDateTime, Duration)

## 📋 Regras de Negócio

- Aluguel de até **12 horas**:
  - Cobrança por hora (arredondada para cima)
- Aluguel acima de **12 horas**:
  - Cobrança por dia (arredondada para cima)
- Imposto:
  - 20% para valores até R$ 100,00
  - 15% para valores acima de R$ 100,00

## ▶️ Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git

2. Compile o projeto:
javac application/Program.java

3. Execute:
java application.Program

🧠 Conceitos Aplicados

Encapsulamento

Inversão de Dependência (DIP)

Interfaces

Separação de responsabilidades

Boas práticas de modelagem

📌 Possíveis Melhorias Futuras

Validação de datas

Tratamento de exceções

Testes unitários com JUnit

Internacionalização de impostos

Projeto desenvolvido para fins de estudo e prática de Java Orientado a Objetos.