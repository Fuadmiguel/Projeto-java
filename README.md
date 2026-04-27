![thumbnail-Desafio Java](https://user-images.githubusercontent.com/66698429/225426397-327dc314-7e00-4ed7-8875-e68d0317e995.png)

---

# 🎵 Desafio Java — Músicas & Podcasts

> *Porque a vida fica melhor com uma boa playlist... e com código bem orientado a objetos.*

---

## O que é isso aqui?

Uma aplicação Java para cadastrar suas **músicas** e **podcasts** preferidos, colocando em prática os pilares da Orientação a Objetos:

| Pilar | O que você vai praticar |
|---|---|
| 🧱 Abstração | Modelar entidades do mundo real em classes |
| 👨‍👩‍👧 Herança | `Musica` e `Podcast` herdam de `Audio` |
| 🔒 Encapsulamento | Atributos privados + getters/setters |
| 🎭 Polimorfismo | Comportamentos diferentes para a mesma interface |

---

## 🔨 O que construir

### Classe `Audio` — a base de tudo
- Atributos: `titulo`, `totalReproducoes`, `totalCurtidas`, `classificacao`
- Métodos: `curte()` e `reproduz()` (incrementam os contadores)
- Encapsulamento com getters e setters

### Classe `Musica` — herda de `Audio`
- Atributos extras: `album`, `cantor`, `genero`
- Sobrescreve `getClassificacao()`:
  - Mais de **2000 reproduções** → classificacao = **10**
  - Abaixo disso → classificacao = **8**

### Classe `Podcast` — herda de `Audio`
- Atributos extras: `apresentador`, `descricao`
- Sobrescreve `getClassificacao()`:
  - Mais de **500 curtidas** → classificacao = **10**
  - Abaixo disso → classificacao = **7**

### Classe `Preferencias` — o coração do polimorfismo
- Método `inclui(Audio audio)` recebe qualquer subtipo de `Audio`
- Exibe mensagens diferentes de acordo com a classificação:
  - Classificacao >= 9 → mensagem de hype total
  - Classificacao < 9 → mensagem mais modesta

### Classe `Principal` — onde a magia acontece
- Instancia uma `Musica` e um `Podcast`
- Usa loops para simular muitas reproduções e curtidas
- Passa tudo para `Preferencias` e observa o polimorfismo em ação

---

## Exemplo de saída esperada

![mensagem](https://user-images.githubusercontent.com/66698429/225436483-20234ade-8dbd-4136-99be-d255fe20e5a4.PNG)

---

## Autor

Feito com cafe e Java por **Fuad Mutran**
