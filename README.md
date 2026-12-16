# NovaPay — Correção de Bug e Testes de Regressão na AWS conduzidos com Agentes de IA

**Papel:** Software Engineer (Dev & QA) · **Contexto:** projeto prático baseado em um cenário real de fintech, plataforma de
pagamentos implantada na minha própria conta AWS · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest ·
Claude Code · Git/GitHub

![Arquitetura da solução](architecture.png)

## O problema
Um lojista reportou uma diferença numa compra de $10.59: o recibo dizia **$10.59**, o dashboard registrou **$10.58**.
Numa plataforma de pagamentos, um centavo a menos é um defeito de precisão financeira. A regra do time para dinheiro:
todo valor é um número inteiro de centavos, nunca um float.

## O que eu fiz (dirigindo um time de agentes de IA)
- Montei um time de agentes de função no Claude Code (`qa-engineer` e `backend-developer`, definidos como arquivos em
  `.claude/agents/`) e um `CLAUDE.md` que diz a regra do dinheiro.
- Reproduzi o defeito com o carrinho exato: $4.85 + $3.55 + $2.19.
- Pedi ao agente `qa-engineer` que provasse o defeito com um teste de regressão que falhou (vermelho) antes de qualquer
  correção.
- Pedi ao agente `backend-developer` a análise de causa raiz e a correção da conta do dinheiro, numa branch só dele
  (`fix/one-cent-rounding`).
- Revisei cada plano antes de dizer pode ir, revisei o pull request eu mesmo e fiz o merge.
- A minha parte, com as minhas palavras: Use o agente backend-developer. Corrija para que o dinheiro seja centavos inteiros desde o começo: transforme o texto de cada    
  preço em centavos com Decimal e um arredondamento explícito ROUND_HALF_UP, some apenas centavos inteiros e mostre o recibo a 
  partir dos mesmos centavos. Nunca use float para dinheiro. Mude só o necessário e depois rode todos os testes. Planeje primeiro  
  e espere o meu OK.

## Resultados
- **Causa raiz encontrada:** o Python soma 4.85 + 3.55 + 2.19 como `10.589999999999998`, e o `int(price * 100)` cortou
  para 1058 centavos.
- **Correção:** dinheiro contado em centavos inteiros desde o início (`Decimal` com `ROUND_HALF_UP` explícito), no
  `app/api/novapay_api.py`.
- **Teste de regressão:** `1 failed` (`assert 1058 == 1059`) antes da correção, **8 passed** depois.
- **Validado de ponta a ponta no deploy no ar:** deploy com `novapay deploy`, mesma compra de novo: **$10.59** no
  recibo e no dashboard.
- **Entregue com revisão:** um pull request com a descrição em palavras simples, revisado e com merge feito.

## O teste
~~~python
def test_bean_and_bloom_cart_is_1059_cents():
      """Bean & Bloom: receipt said $10.59, dashboard $10.58. 485 + 355 + 219 = 1059 cents."""
      _, payment, _ = buy("oat-latte", "blueberry-muffin", "choc-cookie")
      assert payment["amount_cents"] == 1059
~~~

## Evidências
| O que mostra | Print |
|---|---|
| O defeito: recibo $10.59, dashboard $10.58 | ![bug](1.png) ![bug](2.png) |
| Usando o agente de QA para testar o bug| ![plano](3.png) |
| O agente explica o teste que falha | ![agentes](4.png) |
| O código do teste que falha | ![agentes](5.png) |
| Usando o agente para planejar a correção | ![agentes](6.png) |
| O resultado da correção | ![agentes](7.png) |
| Criando uma branch pelo agente | ![agentes](8.png) |
| O pull request | ![agentes](9.png) |
| O merge | ![agentes](11.png) |
| A venda após correção | ![agentes](12.png) ![agentes](13.png) |
| O dashboard no ar com $10.59 depois do deploy | ![no ar](14.png) |


## Como funciona
1. Reproduzir o defeito com o carrinho exato numa cópia do app.
2. Provar o defeito com um teste que falha.
3. Corrigir a conta do dinheiro, rodar os testes até passarem, e fazer o deploy.
4. Comprar o mesmo carrinho de novo no app no ar, depois revisar e fazer o merge do pull request.

## O que eu aprendi
- Dirigir IA é algo bem diferente da velha rotina manual
- Preciso continuar fazendo a mesma inspeção que fazia quando era meu próprio código
- Foi a primeira vez que ouvi a frase "dinheiro nunca é float"

---
Lucas C. Rodrigues · https://www.linkedin.com/in/lucas-rodrigues-android

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
