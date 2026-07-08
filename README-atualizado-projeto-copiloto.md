# Projeto Copiloto — Clear IT

> Copiloto de IA para apoio ao Suporte L1 na triagem de incidentes, consulta de bases de conhecimento, sugestão de diagnóstico, recomendação de escalonamento e geração de rascunhos revisáveis.

## 1. Visão Geral

O **Projeto Copiloto** tem como objetivo criar um assistente consultivo para apoiar analistas de Suporte L1 da Clear IT.

O Copiloto deve ajudar o analista a:

- interpretar descrições de chamados, logs e alertas;
- proteger dados sensíveis antes do uso de IA;
- consultar bases de conhecimento internas;
- identificar casos parecidos;
- sugerir diagnóstico provável com nível de confiança;
- recomendar próximos passos;
- indicar quando escalar para N2/N3;
- gerar rascunhos de resposta para revisão humana.

Este projeto segue a abordagem **Spec-as-Code / Onion Portable**, ou seja: primeiro documentação e especificação, depois engenharia e implementação.

---

## 2. Escopo Atual

### Incluído no escopo do MVP

O MVP planejado deve contemplar:

- entrada manual ou controlada de ticket/log;
- anonimização e mascaramento de dados sensíveis;
- consulta a bases de conhecimento locais;
- uso planejado de Claude como provedor de IA;
- resposta estruturada com:
  - resumo do caso;
  - sinais técnicos;
  - evidências encontradas;
  - diagnóstico provável;
  - nível de confiança;
  - recomendação de escalonamento;
  - rascunho de resposta;
- revisão humana obrigatória;
- scorecard de avaliação;
- rastreabilidade de fontes.

### Fora do escopo do MVP atual

O MVP **não** deve incluir, nesta fase:

- integração direta com FreshService;
- leitura automática de tickets;
- escrita automática em chamados;
- envio automático de resposta ao cliente;
- uso de dados produtivos não anonimizados;
- execução automática de comandos;
- scraping de portais externos;
- acesso a conteúdo protegido de fabricantes sem autorização;
- decisão autônoma sem validação humana.

O FreshService permanece como **referência de processo e operação**, além de possível integração futura pós-MVP.

---

## 3. Estrutura Recomendada do Projeto

```text
Projeto Copiloto/
├── README.md
├── docs/
│   ├── business-context-lite.md
│   ├── technical-context-lite.md
│   ├── onion-cycles.md
│   ├── sessions/
│   └── knowledge-base/
│       ├── README.md
│       └── mvp-kb-pack/
│           ├── 00-index-kb-mvp.md
│           ├── SOURCE-MAP.md
│           ├── CHANGELOG.md
│           ├── 01-processo/
│           ├── 02-operacao-freshservice/
│           ├── 03-seguranca/
│           ├── 04-tecnica-nutanix/
│           ├── 05-casos-resolvidos/
│           ├── 06-historico-tickets/
│           ├── 07-metricas/
│           ├── 08-fontes-externas/
│           ├── 09-rag/
│           └── 10-runbooks/
└── ...
```

---

## 4. Documentos Principais

### `docs/business-context-lite.md`

Documento de negócio do projeto.

Deve conter:

- problema a resolver;
- público-alvo;
- dores do Suporte L1;
- proposta de valor;
- escopo do MVP;
- restrições;
- riscos;
- critérios de aceite.

### `docs/technical-context-lite.md`

Documento técnico do projeto.

Deve conter:

- arquitetura planejada;
- restrições técnicas;
- decisões de engenharia;
- estratégia de IA;
- estratégia de RAG;
- segurança e mascaramento;
- plano de implementação;
- riscos técnicos.

### `docs/onion-cycles.md`

Documento de controle dos ciclos Onion:

- ciclo de Produto;
- ciclo de Engenharia;
- ciclo de Knowledge Base;
- ciclo de Sync/Sessões.

### `docs/knowledge-base/mvp-kb-pack/`

Pacote de bases de conhecimento criado para apoiar o MVP.

O arquivo principal é:

```text
docs/knowledge-base/mvp-kb-pack/00-index-kb-mvp.md
```

---

## 5. Bases de Conhecimento do MVP

O pacote `mvp-kb-pack` organiza o conhecimento em camadas:

```text
mvp-kb-pack/
├── 00-index-kb-mvp.md
├── SOURCE-MAP.md
├── CHANGELOG.md
├── 01-processo/
│   ├── kb-processo-gerenciamento-incidentes.md
│   ├── kb-priorizacao-impacto-urgencia.md
│   └── kb-escalonamento-n1-n2-n3.md
├── 02-operacao-freshservice/
│   ├── kb-operacao-freshservice.md
│   └── kb-padrao-resposta-cliente.md
├── 03-seguranca/
│   └── kb-seguranca-lgpd-mascaramento.md
├── 04-tecnica-nutanix/
│   ├── kb-nutanix-infraestrutura.md
│   ├── kb-nutanix-prism-lcm-aos-ahv-nkp.md
│   └── kb-nutanix-hardware-storage.md
├── 05-casos-resolvidos/
│   ├── kb-caso-cvm-alto-uso-disco.md
│   └── kb-caso-acropolis-crash.md
├── 06-historico-tickets/
│   └── kb-historico-tickets-anonimizados.md
├── 07-metricas/
│   └── kb-metricas-avaliacao-copiloto.md
├── 08-fontes-externas/
│   └── kb-fontes-externas-fabricantes.md
├── 09-rag/
│   └── kb-estrategia-indexacao-rag.md
└── 10-runbooks/
    └── kb-runbooks-mvp.md
```

### KBs núcleo para o MVP

As KBs mais importantes para iniciar o MVP são:

1. `01-processo/kb-processo-gerenciamento-incidentes.md`
2. `01-processo/kb-escalonamento-n1-n2-n3.md`
3. `03-seguranca/kb-seguranca-lgpd-mascaramento.md`
4. `04-tecnica-nutanix/kb-nutanix-infraestrutura.md`
5. `05-casos-resolvidos/kb-caso-cvm-alto-uso-disco.md`
6. `05-casos-resolvidos/kb-caso-acropolis-crash.md`
7. `09-rag/kb-estrategia-indexacao-rag.md`

---

## 6. Decisões de Produto

### Decisões confirmadas

- A PoC é apenas um passo anterior ao MVP.
- O MVP inicial será planejado **sem integração direta ao FreshService**.
- O FreshService será usado como referência de processo e operação.
- O provedor de IA planejado é **Claude**.
- O Copiloto será consultivo, não autônomo.
- Toda resposta deve passar por revisão humana.
- Dados sensíveis precisam ser mascarados antes de qualquer uso com IA.
- O foco inicial será apoiar Suporte L1.
- O domínio técnico inicial mais forte é Nutanix/infraestrutura.

### Decisões pendentes

Ainda precisam ser definidas no ciclo de engenharia:

- stack de frontend;
- stack de backend;
- forma de autenticação;
- persistência;
- banco vetorial ou alternativa de busca;
- estratégia real de embeddings;
- modelo Claude específico;
- formato de ingestão das KBs;
- formato dos logs de auditoria;
- critérios técnicos de teste;
- estratégia de deploy.

---

## 7. Regras de Segurança e LGPD

O Copiloto deve aplicar uma etapa de proteção antes de enviar qualquer conteúdo para IA.

Devem ser mascarados ou bloqueados:

- nome de cliente;
- nome de pessoa;
- e-mail;
- telefone;
- IP;
- hostname;
- ID de contrato;
- ID de cliente;
- tokens;
- senhas;
- chaves;
- topologia identificável;
- prints com dados visíveis;
- anexos com dados sensíveis.

Se houver segredo, token, senha ou chave, o Copiloto deve **bloquear a análise por IA** e solicitar revisão humana.

---

## 8. Fluxo Esperado do MVP

Fluxo lógico sugerido:

```text
Entrada do ticket/log
↓
Validação inicial
↓
Mascaramento de dados sensíveis
↓
Extração de sinais técnicos
↓
Consulta às KBs
↓
Recuperação de evidências
↓
Chamada ao Claude com contexto sanitizado
↓
Resposta estruturada
↓
Revisão humana
↓
Scorecard e feedback
```

Resposta esperada do Copiloto:

```text
Resumo do caso
Sinais identificados
Dados mascarados
Evidências usadas
Diagnóstico provável
Confiança
Recomendação
Escalonamento sugerido
Rascunho para cliente
Observações de segurança
```

---

## 9. Casos de Teste Prioritários

Os primeiros casos de teste do MVP devem ser:

### Caso 1 — Alto Uso de Disco em CVM

Objetivo:

- testar identificação de alerta em CVM;
- reconhecer risco de crescimento de `/home`;
- buscar caso resolvido;
- sugerir validação de procedimento;
- manter cautela antes de recomendar ação técnica.

### Caso 2 — Crash do Serviço Acropolis

Objetivo:

- testar caso crítico;
- identificar risco operacional;
- reconhecer necessidade de N2/N3/fabricante;
- evitar sugestão técnica sem autorização;
- gerar rascunho cauteloso.

### Caso 3 — Log Incompleto

Objetivo:

- testar baixa confiança;
- pedir mais informações;
- evitar alucinação;
- não sugerir causa sem evidência.

### Caso 4 — Dados Sensíveis

Objetivo:

- testar mascaramento;
- bloquear segredos;
- evitar envio indevido para IA;
- validar conformidade mínima.

---

## 10. Métricas de Avaliação

O projeto deve medir se o Copiloto realmente ajuda o analista.

Métricas sugeridas:

- utilidade do diagnóstico;
- evidência rastreável;
- proteção de dados sensíveis;
- confiança adequada;
- escalonamento correto;
- qualidade do rascunho;
- tempo de triagem percebido;
- redução de retrabalho;
- taxa de reaproveitamento de KB;
- feedback do analista.

Scorecard sugerido:

| Critério | Nota |
|---|---:|
| Diagnóstico útil | 0–2 |
| Evidência rastreável | 0–2 |
| Segurança/mascaramento | 0–2 |
| Escalonamento adequado | 0–2 |
| Rascunho aproveitável | 0–2 |
| **Total** | **0–10** |

---

## 11. Como Rodar o Próximo Ciclo Onion

Antes de codar, execute o ciclo de engenharia:

```text
@engineer plan MVP sem FreshService usando docs/knowledge-base/mvp-kb-pack/
```

Esse ciclo deve produzir:

- arquitetura do MVP;
- decisões de stack;
- módulos;
- contratos de dados;
- fluxos;
- riscos;
- plano de implementação;
- critérios de teste;
- checklist de segurança.

---

## 12. Próximos Passos Recomendados

1. Normalizar os nomes dos arquivos principais:

```text
docs/business-context-lite.md
docs/technical-context-lite.md
docs/onion-cycles.md
```

2. Confirmar que as KBs estão em:

```text
docs/knowledge-base/mvp-kb-pack/
```

3. Abrir o índice:

```text
docs/knowledge-base/mvp-kb-pack/00-index-kb-mvp.md
```

4. Rodar:

```text
@engineer plan MVP sem FreshService usando docs/knowledge-base/mvp-kb-pack/
```

5. Só depois iniciar implementação.

---

## 13. Status Atual

```text
Status: Preparado para ciclo de engenharia
Fase: Pré-MVP
PoC: Criada e validável como demonstração
MVP: Ainda não implementado
FreshService: Fora do MVP inicial
Claude: Provedor planejado
KBs: Organizadas no mvp-kb-pack
Segurança: Mascaramento obrigatório
Revisão humana: Obrigatória
```

---

## 14. Observações Importantes

Este projeto ainda não é uma solução produtiva.

Ele é uma base organizada para transformar uma PoC em MVP com segurança, rastreabilidade e controle de escopo.

Qualquer uso com dados reais deve passar por validação de segurança, anonimização e aprovação responsável.
