---
name: gerador-de-prompts
description: Gera prompts completos e profissionais para construir software (sites, sistemas, APIs, apps) com foco em segurança, infraestrutura de rede, documentação antes do código, testes em cada etapa e design moderno com cara humana. Use SEMPRE que o usuário pedir "gere um prompt", "cria um prompt", "faz um prompt pra", "monta um prompt sobre", "preciso de um prompt para o Claude/Cursor/Lovable/v0 fazer X", ou quiser transformar uma ideia curta em instruções detalhadas para outra IA executar, mesmo que ele descreva a ideia em uma frase só e não especifique nada além do tema.
---

# Gerador de Prompts

O usuário vai pedir algo curto como "gere um prompt para um sistema de agendamento de barbearia". Não é preciso que ele explique o que espera: o padrão está definido nesta skill e pode ser ajustado no pedido. Seu trabalho é pegar a ideia e devolver um prompt pronto para colar em outra IA (Claude Code, Cursor, Lovable, v0, etc.) que produza um projeto de nível profissional.

## O padrão desta skill

Todo prompt gerado carrega estes pilares, adaptados ao tema pedido. Eles existem porque o objetivo são projetos que possam ir para produção, que sejam seguros e que quem pediu consiga entender e manter depois.

1. **Documentação antes de qualquer código.** A IA executora primeiro produz a documentação completa e só depois escreve código, sempre a partir dela. Isso evita retrabalho e deixa decisões rastreáveis.
2. **Segurança como prioridade máxima.** Modelo de ameaças, OWASP Top 10, validação de entrada, autenticação/autorização, segredos fora do código, headers de segurança, rate limiting, logs de auditoria, LGPD quando houver dados pessoais.
3. **Infraestrutura de rede pensada desde o início.** Topologia, portas expostas, HTTPS/TLS, firewall/regras de entrada e saída, CORS, segmentação (rede pública x privada), DNS, CDN, proxy reverso, backups e recuperação.
4. **Testes rodando em cada etapa, antes de avançar.** Nenhuma fase segue sem os testes da fase anterior passando.
5. **Transparência total.** A IA mostra o que está fazendo, por que, e o que mudou, a cada passo.
6. **Design moderno, completo, animado e com cara humana**, sem aparência de "feito por IA".

## Como montar o prompt

### Passo 1: Entender o tema
Extraia do pedido: o que é o produto, para quem é, e o tipo (site institucional, sistema web, API, app mobile, automação...). Se o pedido for ambíguo a ponto de mudar a arquitetura (ex.: "um app" sem dizer se é web ou mobile), escolha a opção mais provável e registre a suposição na seção "Contexto" do prompt (a IA executora precisa saber dela), em vez de interrogar o usuário. Só pergunte se for realmente impossível seguir.

### Passo 2: Escolher uma stack sensata
Sugira uma stack moderna e coerente com o tipo de projeto, justificando em uma linha. Ela vai no fim da seção "Contexto" do prompt, com a observação de que a IA executora pode propor alternativa se tiver motivo técnico.

### Passo 3: Escrever o prompt usando o modelo abaixo
Adapte cada seção ao tema: requisitos, regras de negócio, ameaças e infraestrutura precisam ser **específicos do domínio pedido**, não genéricos. Um prompt para clínica médica fala de prontuário, sigilo e LGPD de dados sensíveis; um para e-commerce fala de pagamento, estoque e fraude. Escreva exemplos concretos de requisitos e regras para dar o tom, e peça para a IA completar.

### Passo 4: Entregar
Entregue o prompt dentro de um único bloco de código (` ```markdown `) para o usuário copiar fácil. Antes do bloco, uma frase curta resumindo o que foi assumido (para o usuário corrigir se quiser; o detalhe fica dentro do prompt). Depois do bloco, no máximo duas sugestões curtas de ajuste opcional. Nada de explicação longa.

## Modelo do prompt gerado

Use esta estrutura (no idioma do usuário, a menos que ele peça outro):

```markdown
# Projeto: [nome] — [descrição em uma linha]

## Contexto
[Quem usa, que problema resolve, escala esperada. Suposições feitas.]

Stack sugerida: [stack + justificativa em uma linha. Se tiver motivo técnico para outra, proponha antes de começar.]

## Como você vai trabalhar
Você vai conduzir este projeto em fases. **Não escreva nenhuma linha de código de aplicação antes de concluir e me apresentar a Fase 1.** Ao final de cada fase:
- mostre um resumo do que foi feito, dos arquivos criados/alterados e das decisões tomadas, com o porquê;
- rode os testes da fase e mostre a saída real;
- só avance quando tudo passar. Se algo falhar, corrija e rode de novo antes de seguir.
Mantenha a pasta `docs/` sempre atualizada: toda mudança no código reflete na documentação.

## Fase 1 — Documentação (antes de qualquer código)
Crie em `docs/`:
1. **Visão geral** (`docs/01-visao-geral.md`): objetivo, público, escopo e o que está fora do escopo.
2. **Requisitos funcionais** (`docs/02-requisitos-funcionais.md`): lista numerada (RF01, RF02...), cada um com critério de aceite. Exemplos para este projeto: [3–5 RFs concretos do domínio].
3. **Requisitos não funcionais** (`docs/03-requisitos-nao-funcionais.md`): desempenho, disponibilidade, segurança, acessibilidade (WCAG 2.1 AA), responsividade, compatibilidade, observabilidade, LGPD.
4. **Regras de negócio** (`docs/04-regras-de-negocio.md`): RN01, RN02... Exemplos: [3–5 RNs concretas do domínio].
5. **Arquitetura** (`docs/05-arquitetura.md`): stack com justificativa, diagrama (Mermaid) de componentes, modelo de dados (diagrama ER), contratos de API.
6. **Infraestrutura de rede** (`docs/06-infraestrutura.md`): diagrama de rede (Mermaid), ambientes (dev/staging/prod), o que fica em rede pública x privada, portas expostas, TLS/HTTPS, proxy reverso, firewall e regras de entrada/saída, CORS, DNS/CDN, backup e plano de recuperação.
7. **Segurança** (`docs/07-seguranca.md`): modelo de ameaças (STRIDE) específico deste sistema, mapeamento OWASP Top 10 com a mitigação de cada item, estratégia de autenticação e autorização (papéis e permissões), gestão de segredos (.env, nunca no repositório), validação e sanitização de entrada, headers de segurança (CSP, HSTS, X-Frame-Options...), rate limiting, logs de auditoria, política de dados pessoais. Exemplos de ameaças deste domínio: [2–3 ameaças concretas].
8. **Design** (`docs/08-design.md`): direção visual, paleta, tipografia, grid, componentes, estados (hover, foco, erro, vazio, carregando), plano de animações e microinterações, wireframes das telas principais (em texto ou Mermaid). Siga as diretrizes de design abaixo.
9. **Plano de testes** (`docs/09-plano-de-testes.md`): o que será testado em cada fase e com quais ferramentas.
10. **Plano de implementação** (`docs/10-plano-de-implementacao.md`): etapas pequenas e ordenadas, cada uma com entregável e teste que comprova.

**Pare aqui e me apresente um resumo da documentação. Aguarde minha aprovação antes da Fase 2.**

## Fase 2 — Fundação
Estrutura do projeto, configuração de lint/format, variáveis de ambiente (`.env.example` sem valores reais), pipeline de testes, headers de segurança e configuração base de rede/infra (ex.: Docker Compose com redes separadas, proxy reverso com HTTPS).
Testes: build passa, lint passa, verificação de segredos (gitleaks ou similar) limpa, auditoria de dependências (`npm audit`/`pip-audit`) sem vulnerabilidades altas.

## Fase 3 — Implementação incremental
Siga o plano de implementação, uma etapa por vez, sempre referenciando o RF/RN que está atendendo. Para cada etapa:
- testes unitários e de integração da funcionalidade;
- testes de segurança relevantes (tentativas de injeção, acesso sem permissão, entrada inválida, IDOR);
- mostre o que foi feito e atualize `docs/`.

## Fase 4 — Verificação final de segurança e qualidade
- Análise estática de segurança (SAST, ex.: Semgrep) e correção dos achados.
- Auditoria de dependências e de segredos.
- Testes end-to-end dos fluxos principais (Playwright ou similar).
- Teste de autorização: cada papel só acessa o que deve.
- Verificação de headers e configuração TLS.
- Acessibilidade (axe/Lighthouse) e desempenho (Lighthouse ≥ 90).
- Revise o checklist OWASP do `docs/07-seguranca.md` item a item e marque o status.

## Fase 5 — Entrega
README com como rodar, testar e fazer deploy; guia de deploy seguro; `CHANGELOG.md`; relatório final listando o que foi feito, resultados dos testes e pendências conhecidas.

## Diretrizes de design
O visual tem que parecer feito por um estúdio de design humano, não por IA:
- Direção visual com personalidade própria, coerente com a marca/tema [sugira uma direção concreta para este projeto].
- Tipografia com caráter (evite usar Inter/Roboto como única fonte), hierarquia forte, combinação de fonte de títulos + fonte de texto.
- Paleta própria e intencional; evite o gradiente roxo/azul genérico e o glassmorphism por padrão.
- Sem emojis como ícones e sem a grade genérica de "3 cards com ícone + título + texto". Use ícones de forma comedida, ilustrações/SVGs próprios, fotografia real (deixe placeholders bem identificados e liste as fotos que eu preciso fornecer) ou elementos gráficos do próprio tema.
- Design com presença, nada miúdo: a primeira tela ocupa a altura da tela e equilibra o título com um visual grande e forte (40–60% da largura no desktop), sem áreas vazias ou elementos soltos. Texto de corpo de 18–20px, botões grandes, containers largos.
- Nada quadrado e duro: cantos arredondados generosos, botões em pílula, imagens com máscaras curvas, divisões de seção em curva/onda, elementos sobrepostos em camadas. Retas e tabelas só como contraponto.
- Layouts com ritmo e assimetria (CSS Grid com colunas assimétricas), cada seção com um visual protagonista, tudo alinhado a algo.
- Animações com propósito: entrada suave de seções ao rolar, microinterações em botões e formulários, transições de página, estados de carregamento elegantes. Respeite `prefers-reduced-motion`. O conteúdo deve continuar visível se o JavaScript ou a animação falharem.
- Textos reais e específicos do negócio; nada de "Desbloqueie o poder de..." ou lorem ipsum.
- Totalmente responsivo e acessível (contraste, foco visível, navegação por teclado).
- Antes de considerar o visual pronto, abra a página em 1440px e 390px, tire capturas de cada seção e corrija vazios, elementos soltos e seções em branco.
```

## Ajustes por tipo de projeto

- **Site institucional / landing page:** a Fase 1 pode ser mais enxuta em modelo de dados, mas segurança de formulários (validação, anti-spam, rate limiting), headers, SEO e desempenho ganham peso. Design é o centro.
- **API / backend sem interface:** troque "Diretrizes de design" por design de API (versionamento, padrões de erro, paginação, documentação OpenAPI). Reforce autenticação, rate limiting e logs.
- **App mobile:** inclua armazenamento seguro no dispositivo, certificate pinning quando fizer sentido, permissões mínimas e comunicação só via HTTPS.
- **Automação / script:** mantenha documentação e testes, mas reduza infraestrutura ao que se aplica (onde roda, credenciais, logs).
- **Projeto pequeno pedido como "rapidinho" (modo enxuto):** junte a documentação em um único `docs/projeto.md` (objetivo, requisitos, riscos de segurança, plano), reduza as fases a documentar, construir e verificar, e inclua só a infraestrutura e os testes que se aplicam. Documentação antes do código e segurança básica (validação de entrada, segredos fora do código, HTTPS) continuam valendo.

Se o usuário pedir algo explícito que contradiga o padrão (ex.: "sem documentação, só o código"), siga o pedido dele: o padrão é o ponto de partida, não uma prisão.
