---
name: ivypay
description: o que a próxima sessão precisa saber do IvyPay para não recomeçar do zero
type: project
---

# Memória do projeto

Guarde aqui só o que não dá para descobrir lendo o código ou o histórico: decisões, preferências, pendências e aprendizados. Nunca e-mail, telefone, tokens, chaves ou senhas.

## Estado (2026-12-21)

- Repositório público `ivygabriell/IvyPay`, branch principal `main`, método 22.0.0.
- `main` protegida: só por PR, com os checks "Testes, tipos e build" e "Política de integração" e a branch em dia. Quem administra ainda pode passar por cima numa emergência.
- Etiquetas `precisa-da-sua-aprovacao` e `lead-integra` criadas.
- Commits deste repositório usam o e-mail `noreply` do GitHub (configuração local do Git), porque o repositório é público.
- Ainda não há código nem stack. O CI passa com o aviso de stack não definida e de `actions/checkout@v4` em Node 20.
- Fase atual: 2, requisitos em `processo/requisitos.md` aguardando aprovação.

## Quem é a pessoa e como trabalha

- Respostas em português, explicando termos técnicos em linguagem simples: a pessoa já perguntou o que eram as etiquetas e a proteção da `main`.
- Desenvolve sem equipe, com foco em Java e no mercado financeiro. Gasto extra zero e sem data marcada (suposições aceitas na Fase 0).

## Decisões da pessoa (Fase 0, 2026-12-21)

- **O que é:** um gateway de pagamentos que nasce como o processador do ecossistema da pessoa (IvyBanking em primeiro lugar, depois IvyRisk) e depois é vendido a outras empresas, com taxas menores que as dos concorrentes e melhorias onde eles falham.
- **Modelo de receita futuro:** adesão (setup), mensalidade e taxa por transação, cobradas das empresas.
- **Versão 1:** qualidade profissional em simulação, sem dinheiro real. O dinheiro real é uma etapa própria, com autorização da pessoa.
- **Escopo da versão 1:** Pix, cartão de crédito e mensalidade, entregues nessa ordem. Painel da empresa e página de pagamento, num site que funciona no celular e no computador.
- **Regra fixa:** o número do cartão nunca passa pelos servidores do IvyPay.
- **Fora da versão 1:** dinheiro real, contratos com instituições, cadastro aberto de empresas, boleto, parcelamento, aplicativo e integração com o IvyRisk.

## Pendências

- Aprovar os requisitos, os pesos e a ordem (PR dos requisitos).
- Decidir na aprovação: limite de R$ 10.000,00 por cobrança (R-04); taxa não devolvida no estorno (R-13); prazos de atraso e cancelamento (R-18); valores de exemplo da tabela de taxas (R-08).
- Fase 1: comparar provedores com ambiente de testes gratuito para Pix e cartão.
- Depois: identidade visual e telas com o Designer (pedir as referências da pessoa primeiro), spec, `CONSTRAINTS.md` e mapa de riscos.
- Ajustar `processo/aprovacoes.json` e o CI à stack no primeiro PR depois da spec.
- Antes do primeiro código: anotar o arquivo do Penpot na linha `Telas:` do `processo/DESENVOLVIMENTO.md`.

## Referências

- IvyBanking (`ivygabriell/IvyBanking`): hoje um projeto de estudo em Java no terminal, com o código no início. Não tem clientes nem cobranças.
- IvyRisk (`ivygabriell/IvyRisk`): preparado com o método, ainda sem código.

## Tarefas (issue · trilha · sessão · passagens · retrabalho · consumo)

- Requisitos da versão 1 · Básico · Lead · nenhuma · sem retrabalho · sessão da Lead

**Why:** o projeto atravessa muitas sessões, e a próxima precisa saber o alvo e as decisões sem refazer a entrevista.
**How to apply:** leia antes de agir e atualize ao fim de cada fase, numa branch, junto com o trabalho da fase.
