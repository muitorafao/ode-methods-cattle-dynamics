# 🐂 ODE Methods & Cattle Herd Dynamics

Modelagem da **dinâmica populacional de um rebanho de cria** usando equações diferenciais ordinárias (EDOs) e métodos numéricos de um passo — projeto desenvolvido ao final da graduação em **Matemática Aplicada a Negócios (USP Ribeirão Preto)**.

---

## Contexto

Há 4 anos iniciei uma bolsa de ensino (PUB) para escrever uma apostila de Métodos Numéricos para EDOs. Essa semana fiz a prova final da mesma disciplina.

Este repositório fecha esse ciclo: pega a teoria da apostila (EDOs de 1ª ordem, Euler, Ponto Médio, RK4) e leva um passo adiante — um **sistema de EDOs** aplicado à dinâmica de rebanho bovino, área em que trabalho como analista de inteligência de mercado no agronegócio.

---

## O que está aqui

```
projeto_Metodos_Numericos.ipynb   ← notebook principal (46 células)
```

### Estrutura do notebook

| Parte | Conteúdo |
|---|---|
| **I — Fundamentos** | Técnicas analíticas: separáveis, lineares, Bernoulli — com `sympy` |
| **II — Métodos de um passo** | Euler, Ponto Médio e RK4 implementados do zero; comparação de precisão |
| **III — A ponte** | Por que o RK4 escalar se estende naturalmente a sistemas vetoriais |
| **IV — Projeto rebanho** | Sistema de EDOs para fêmeas F(t) e machos M(t) de um rebanho de cria |

### O modelo do rebanho

$$\frac{dF}{dt} = \frac{1}{2}\,r\,F\!\left(1-\frac{F+M}{K}\right) - m_F F - v_F F + c_F$$

$$\frac{dM}{dt} = \frac{1}{2}\,r\,F\!\left(1-\frac{F+M}{K}\right) - m_M M - v_M M$$

O modelo incorpora:
- **Capacidade de suporte** do pasto (termo logístico — raiz no Verhulst, 1840)
- **Assimetria fêmea/macho**: nascimentos dependem só de $F$, por isso fêmeas valem mais
- **Decisões de manejo**: taxas de venda $v_F$, $v_M$ e compra de matrizes $c_F$
- **Análise econômica**: receita acumulada e **valor presente** do fluxo de caixa

---

## Como rodar

```bash
git clone https://github.com/seu-usuario/ode-methods-cattle-dynamics
cd ode-methods-cattle-dynamics
pip install numpy matplotlib sympy
jupyter notebook projeto_Metodos_Numericos.ipynb
```

Não há dependências além do stack científico padrão. Testado com Python 3.10+.

---

## Resultados

| Cenário | Fêmeas (t=20) | Receita líquida 20 anos |
|---|---|---|
| Natural (sem manejo) | 488 | — |
| Venda de machos | 810 | R$ 3,5 M |
| Manejo completo | 760 | R$ 5,7 M |
| VP (10% a.a.) | — | R$ 2,0 M |

---

## Stack

`Python` · `NumPy` · `Matplotlib` · `SymPy` · `Jupyter`

---

## Referências

- Burden & Faires — *Análise Numérica*, 8ª ed., Cengage Learning
- Apostila PUB/USP (2023): *Métodos Numéricos para EDOs e Aplicações a Negócios*
- Verhulst, P.F. (1838) — Modelo Logístico

---

*Matemática Aplicada a Negócios — FFCLRP/USP, 2026*
