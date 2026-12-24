# 🎵 Minhas Músicas — Java & Programação Orientada a Objetos (OOP)

> **Sobre esta branch:** Esta branch contém o desenvolvimento de uma aplicação de console em **Java** focada na aplicação prática dos pilares da **Programação Orientada a Objetos (POO)**, modelando um sistema de gerenciamento e classificação de áudios (músicas e podcasts).

---

## 🎯 Objetivo do Projeto

O projeto simula o núcleo de uma plataforma de streaming de áudio, demonstrando como estruturar classes reutilizáveis, extensíveis e de fácil manutenção sem acoplamento excessivo.

### Conceitos e Boas Práticas Aplicados
* **Abstração & Encapsulamento:** Modelagem da classe base `Audio` com atributos protegidos e métodos de controle de interação (reprodução, curtidas e classificação).
* **Herança:** Especialização das classes `Musica` e `Podcast` estendendo os comportamentos comuns de `Audio`.
* **Polimorfismo:** Sobrescrita de métodos de classificação/avaliação conforme a regra de negócio de cada tipo de mídia e processamento genérico na classe `MinhasPreferidas`.
* **Organização em Pacotes:** Separação entre o ponto de entrada da aplicação (`principal`) e as regras de domínio (`minhasmusicas`).

---

## 📂 Estrutura do Projeto

```text
src/
├── minhasmusicas/
│   ├── Audio.java              # Classe base com atributos e comportamentos comuns
│   ├── Musica.java             # Subclasse especializada para músicas
│   ├── Podcast.java            # Subclasse especializada para podcasts
│   └── MinhasPreferidas.java   # Serviço para avaliação e destaque de conteúdos
└── principal/
    └── Principal.java          # Classe main responsável por executar os cenários
```[cite: 1]

---

## 🛠️ Tecnologias Utilizadas

* **Java** (JDK)
* **IntelliJ IDEA** (configuração de projeto `.iml` presente no repositório)[cite: 1]

---

## ▶️ Como Executar Localmente

1. Clone o repositório e mude para esta branch:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   git checkout <NOME_DA_BRANCH>
