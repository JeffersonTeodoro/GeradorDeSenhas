# 🔐 Projeto Gerador de Senhas em Java

Este projeto é uma aplicação simples em **Java** que permite gerar **senhas seguras e aleatórias** com base no comprimento definido pelo usuário via terminal.

O objetivo é praticar conceitos como:

* Geração de números aleatórios seguros
* Manipulação de strings
* Entrada de dados pelo console
* Boas práticas em Java

---

## 🚀 Funcionalidades

* Geração de senhas aleatórias
* Definição do comprimento da senha pelo usuário
* Uso de caracteres:

    * Letras maiúsculas e minúsculas
    * Números
    * Caracteres especiais
* Geração segura utilizando `SecureRandom`

---

## 🛠️ Tecnologias Utilizadas

* **Java**
* `SecureRandom`
* `Scanner`
* Programação orientada a objetos básica

---

## 📂 Estrutura do Projeto

```
ProjetoGeradorDeSenhas/
│
├── ProjetoGeradorDeSenhas.java
└── README.md
```

---

## ▶️ Como Executar o Projeto

### 1️⃣ Clone o repositório

```bash
git clone https://github.com/seu-usuario/ProjetoGeradorDeSenhas.git
```

### 2️⃣ Acesse a pasta do projeto

```bash
cd ProjetoGeradorDeSenhas
```

### 3️⃣ Compile o arquivo

```bash
javac ProjetoGeradorDeSenhas.java
```

### 4️⃣ Execute o programa

```bash
java ProjetoGeradorDeSenhas
```

---

## 💡 Exemplo de Uso

```text
Digite o comprimento da senha que deseja: 12
Senha gerada: A9#fT2@xQ!pL
```

---

## 🔐 Segurança

A geração da senha utiliza a classe `SecureRandom`, recomendada para criação de valores aleatórios mais seguros, ideal para senhas e tokens.

---

## 🎯 Possíveis Melhorias Futuras

* Escolher tipos de caracteres (letras, números, símbolos)
* Interface gráfica (JavaFX)
* Copiar senha automaticamente para a área de transferência
* Validação de tamanho mínimo e máximo

---

## 👨‍💻 Autor

Desenvolvido por **Jefferson França**
📚 Estudando Java e desenvolvimento de software

---

## 📄 Licença

Este projeto é livre para uso educacional e estudos.
Sinta-se à vontade para modificar e melhorar 🚀
