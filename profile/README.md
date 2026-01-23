# 🧩 Iron Frame - Empresa de Tecnologia - Mini Fábica de Software

Plano de criação e operação de uma agência/serviço web focado em **sites, landing pages e pequenos sistemas**, com **manutenção recorrente** e **processos profissionais**.

---

## 1️⃣ Visão Geral do Modelo

### Proposta de valor

Entrega de **soluções web completas**, onde o cliente não precisa lidar com aspectos técnicos.

**Você entrega:**

* Sites institucionais
* Landing pages
* Pequenos sistemas web
* Desenvolvimento, deploy, manutenção, atualizações e segurança

**O cliente recebe:**

* Um site/sistema funcional
* Estabilidade, manutenção e suporte contínuos
* Tranquilidade (não precisa entender tecnologia)

---

## 2️⃣ Modelo de Negócio

### Estrutura de receita

1. **Setup inicial**

   * Valor fixo para desenvolvimento ou personalização do template
   * Gera entrada de caixa imediata

2. **Manutenção mensal (recorrência)**

   * Atualizações
   * Correções
   * Backups
   * Suporte técnico

### Benefícios do modelo

* Receita previsível
* Baixo risco
* Fácil escala
* Possível operação individual no início

---

## 3️⃣ Público-Alvo

* Pequenas empresas
* Profissionais liberais
* Negócios locais
* Prestadores de serviço

Clientes normalmente **leigos em tecnologia**, que valorizam resultado e suporte contínuo.

---

## 4️⃣ Posicionamento e Ética

### Posicionamento recomendado

* **Micro-fábrica de software especializada** em sites, landing pages e pequenos sistemas
* Linguagem acessível, sem termos técnicos desnecessários
* Não posso me posicionar como um "freela" para não me desvalorizar mas também não posso me apresentar como um especialista para manter a honestidade

### Comunicação ética

* Não prometer sistemas corporativos complexos
* Deixar claro escopo e limites
* Explicar responsabilidades de forma simples

**Mensagem-chave ao cliente:**

> “Você é o dono do site, do domínio e da hospedagem. Nós cuidamos de toda a parte técnica, atualizações, backups e segurança.”

---

## 5️⃣ Estrutura Técnica

### GitHub Organization

* Uma organização com o nome da agência
* Um repositório privado por cliente

**Padrão de branches:**

```
cliente-x-site
├── dev   # desenvolvimento e testes
└── prod  # produção e deploy automático para o servço de hospedagem
```

**Fluxo:**

1. Desenvolvimento e manutenção → `dev`
2. Testes e validação → merge `dev → prod`
3. Deploy automático via Hostinger

**Benefícios:**

* Histórico completo
* Reversão de mudanças
* Padronização e escalabilidade

---

### Hospedagem (Hostinger)

**Modelo adotado:**

* Cada cliente possui sua própria hospedagem (paga por ele)
* Você recebe acesso administrativo

**Vantagens:**

* Nenhum custo fixo para você
* Cliente é o dono legal da hospedagem
* Controle total de deploy, backups e manutenção

**Boas práticas:**

* Um banco de dados por cliente
* Variáveis sensíveis fora do Git (`.env`)
* Backups regulares
* Estrutura separada por cliente

---

### Domínio

* Domínio registrado **no nome do cliente**
* Você auxilia em:

  * Escolha do domínio
  * Registro
  * Configuração de DNS

**Fluxo simplificado:**

1. Cliente registra o domínio
2. Você configura DNS
3. Domínio aponta para a hospedagem
4. Deploy automático do site

---

## 6️⃣ Templates e Produtividade

Para tornar o trabalho mais simples e a entrega mais rápida temos alguns modelos prontos para cada um dos nossos produtos. A ideia é escolher aquele que mais se adeque com o que o cliente busca.

### Templates base

* Sites institucionais (3–5 modelos)
* Landing pages (2–3 modelos focados em conversão)
* Sistema base modular

  * Login
  * CRUD
  * Dashboard simples

### Benefícios

* Redução drástica do tempo de entrega
* Qualidade consistente
* Aumento de margem
* Base para futuros micro-SaaS

---

## 7️⃣ Escopo e Contrato

### Escopo fechado

Documento simples definindo:

* O que está incluso
* Limite de páginas/seções
* Número de revisões
* O que é cobrado à parte

### Contrato de manutenção

Inclui:

* Suporte
* Correções
* Atualizações
* Backups
* SLA básico
* Procedimento de cancelamento;

É muito importante construir alguns modelos de contrato padronizados:

* Contrução do setup
* Manutenção
* COntrução do setup + Manutenção

**Cancelamento:**

* Cliente mantém domínio e hospedagem
* Você entrega repositório ou transfere deploy

---

## 8️⃣ Estrutura de Preços (Exemplo)

_Essa tabela de preços ainda é provisória._

**Sites institucionais**

* Setup: R$ 1.200
* Manutenção: R$ 120/mês

**Landing pages**

* Setup: R$ 800
* Manutenção: R$ 90/mês

**Sistemas web simples**

* Setup: R$ 3.000+
* Manutenção: R$ 300/mês

### Cobranças

Penso em fazer contratos semestrais com pagamentos mensais podendo ser cancelados por ambas as partes a qualquer momento. Em um primeiro momento acredito que possamos receber via PIX. Caso o cliente não pague até o prazo combinado preciso estimular formas de fazer essa cobrança. Nenhuma manutenção no site pode ser feita com inadinplencia. Além disso corro o risco do cliente se recusar a pagar se tivermos manutençãoe pentendentes.

---

## 9️⃣ Execução – Passo a Passo

1. Fechamento do contrato
2. Cliente registra domínio e cria hospedagem
3. Criação do repositório no GitHub
4. Conexão do `prod` com a Hostinger
5. Configuração de DNS
6. Desenvolvimento via template ou customização
7. Merge `dev → prod`
8. Deploy automático
9. Início da manutenção mensal

---

## 🔟 Processo de Venda Inicial

* Abordagem local (comércios, profissionais, indicações)
* Instagram - preciso ciar uma conta e divulgar o projeto, posso preparar diversas postagens e deixar tudo agendado para um determinado período. Além disso devo ficar de olho na DM e no email da empresa para prospectar e aguardar novos cliente. Ainda não sei ao certo se devo usar o email da empresa ou meu whatsapp pessoal como canal de comunicação oficial.
* Oferta clara:

> “Site profissional com entrega rápida e manutenção inclusa.”

---

## 1️⃣1️⃣ Escala Controlada

Após 10–20 clientes:

* Padronizar checklists
* Automatizar deploy
* Terceirizar adaptações simples
* Ajustar preços para novos clientes
* Evoluir sistemas para micro-SaaS

---

## ✅ Benefícios Gerais do Modelo

* Nenhum custo fixo
* Receita recorrente
* Alta percepção de profissionalismo
* Controle total do código
* Facilidade de manutenção
* Escalabilidade real

---

## 🧠 Regra de Ouro

> **Não venda código. Venda solução, segurança e tranquilidade.**

---
