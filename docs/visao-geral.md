# Visão geral — Tributos-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/receitas` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura.

## Estado atual (01/01/2027)

- **Onde vive:** área existente do SIAFIC-IA — arrecadação municipal. Abre pelo painel único, na rota `/gestor/receitas`.
- **Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema, com usuário próprio que só grava no seu) e React com o visual do EscolaIA, BRASMASTER no rodapé.
- **O que já funciona:** a área existe no SIAFIC-IA e é ampliada a partir do que já está lá, sem refazer. A lista de módulos desta documentação é o escopo de referência — nem tudo está necessariamente implantado.
- **O que ainda é plano:** conferir regras e fluxos com a secretaria responsável e ligar as integrações oficiais.
- **Demonstração:** pelo painel único da plataforma, com dados fictícios (acesso interno; nenhum endereço público é publicado neste repositório).

## Objetivo

apoiar o cadastro, lançamento, arrecadação e fiscalização dos tributos de competência municipal.

## Problema que resolve

cadastros fragmentados, baixa integração entre setores e dificuldade de acompanhar arrecadação e inadimplência.

## Público-alvo

Secretaria de Fazenda, setor tributário, fiscalização e contribuintes.

## Contexto

Parte do catálogo da Prefeitura Digital de Eirunepé: arquitetura modular, cada sistema com seu domínio funcional, integrável a serviços comuns de identidade, protocolo, notificações, relatórios, interoperabilidade e auditoria.

## Princípios comuns

- **Segurança:** autenticação forte, autorização por perfil e princípio do menor privilégio.
- **LGPD:** finalidade, minimização, controle de acesso, retenção e rastreabilidade de dados pessoais.
- **Auditoria:** registro de ações administrativas relevantes, autoria, data/hora e histórico de alterações.
- **Interoperabilidade:** APIs documentadas e integração por padrões abertos sempre que possível.
- **Operação municipal:** suporte a conectividade limitada, contingência e sincronização quando aplicável.
- **IA responsável:** IA como apoio à classificação, busca, extração e elaboração de minutas; decisões administrativas permanecem sob responsabilidade de agentes públicos.
- **Acessibilidade:** interfaces responsivas, linguagem clara e compatibilidade com tecnologias assistivas.

**Observação:** alíquotas, regras, fórmulas e procedimentos dependem da legislação tributária vigente de Eirunepé; não devem ser presumidos.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
