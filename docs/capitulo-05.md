# 🔢 Capítulo 5 — Word Counting

> *"The same word can be counted in different ways depending on the purpose of the analysis."*

---

## 🎯 Objetivo

Compreender os diferentes métodos de contagem de palavras utilizados na Linguística: **Word Tokens**, **Word Types** e **Lexemes**.

---

## 📚 O que é Word Counting?

**Word Counting** é o processo de contar palavras em um texto.

Dependendo do objetivo da análise, uma mesma palavra pode ser contabilizada de maneiras diferentes.

Os três principais métodos são:

- 🔢 Word Tokens
- 📝 Word Types
- 📖 Lexemes

---

## 🔢 Word Tokens

Os **Word Tokens** representam **todas as palavras que aparecem no texto**, incluindo as repetições.

### Exemplo

```
The cat chased the cat.
```

Contagem:

| Palavra | Token |
|----------|------:|
| The | 1 |
| cat | 1 |
| chased | 1 |
| the | 1 |
| cat | 1 |

➡️ **Total de Tokens: 5**

---

## 📝 Word Types

Os **Word Types** representam apenas as **palavras diferentes**, ignorando as repetições.

### Exemplo

```
The cat chased the cat.
```

Palavras diferentes:

- the
- cat
- chased

➡️ **Total de Types: 3**

---

## 📖 Lexemes

Um **Lexeme** reúne todas as formas flexionadas de uma mesma palavra.

### Exemplo

```
play
plays
played
playing
```

Todas pertencem ao mesmo **Lexeme: PLAY**.

Outro exemplo:

```
study
studies
studied
studying
```

Todas pertencem ao **Lexeme: STUDY**.

---

## ⚖️ Comparando os conceitos

| Conceito | O que conta? |
|-----------|--------------|
| Word Tokens | Todas as ocorrências das palavras |
| Word Types | Apenas palavras diferentes |
| Lexemes | Todas as formas de uma mesma palavra |

---

## 💡 Exemplo completo

Texto:

```
The boy plays football.

The boys played yesterday.
```

### Tokens

The • boy • plays • football • The • boys • played • yesterday

➡️ **8 Tokens**

---

### Types

The • boy • plays • football • boys • played • yesterday

➡️ **7 Types**

---

### Lexemes

- THE
- BOY
- PLAY
- FOOTBALL
- YESTERDAY

➡️ **5 Lexemes**

---

## 🎓 O que lembrar para a prova

- ✅ Tokens contam todas as palavras.
- ✅ Types contam apenas palavras diferentes.
- ✅ Lexemes agrupam diferentes formas da mesma palavra.
- ✅ O método de contagem depende do objetivo da análise linguística.

---

## 💡 Resumo

A contagem de palavras pode ser realizada de diferentes maneiras. Os **Word Tokens** contabilizam todas as ocorrências das palavras, os **Word Types** consideram apenas as palavras distintas e os **Lexemes** agrupam diferentes formas de uma mesma palavra em uma única unidade lexical.

---

> 📚 **Resumo da disciplina de Habilidades Integradas em Língua Inglesa**  
> Capítulo 5 de 6 • Desenvolvido por Marcos Vinicius De Lira Lourenço  
> 🎓 Licenciatura em Letras • UFAPE