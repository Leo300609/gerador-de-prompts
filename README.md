# Gerador de Prompts

**Você diz o tema em uma frase. O Claude devolve um prompt profissional, pronto para colar em qualquer IA de código.**

Uma skill para o [Claude Code](https://claude.com/claude-code) que transforma pedidos curtos como *"gere um prompt para um sistema de agendamento de barbearia"* em um roteiro completo de construção de software. O roteiro tem documentação antes do código, segurança como prioridade, infraestrutura de rede pensada desde o início, testes em cada etapa e design com cara humana.

Você não precisa repetir o que espera toda vez. O padrão já está na skill.

---

## O problema

Quando você pede para uma IA "fazer um sistema", ela costuma:

- sair escrevendo código sem entender o que precisa ser construído;
- esquecer segurança até alguém encontrar uma falha;
- não documentar nada, e ninguém sabe por que as decisões foram tomadas;
- pular os testes ou rodar só no final, quando tudo já está quebrado;
- entregar um visual genérico, com cara de IA.

Esta skill faz o prompt já chegar exigindo o contrário de tudo isso.

## O que todo prompt gerado exige

| Pilar | O que a IA executora vai ter que fazer |
|---|---|
| **Documentação primeiro** | Antes de qualquer linha de código: visão geral, requisitos funcionais e não funcionais, regras de negócio, arquitetura, modelo de dados, contratos de API, plano de testes e plano de implementação. Depois **para e espera a sua aprovação**. |
| **Segurança** | Análise de ameaças (STRIDE) específica do sistema, cada item do OWASP Top 10 com sua mitigação, autenticação e permissões por papel, segredos fora do código, validação de entrada, headers de segurança, rate limiting, logs de auditoria, LGPD. |
| **Infraestrutura de rede** | Diagrama de rede, ambientes (dev, staging, prod), o que fica em rede pública ou privada, portas expostas, HTTPS/TLS, firewall, proxy reverso, CORS, DNS/CDN, backup e recuperação. |
| **Testes em cada etapa** | Nenhuma fase avança sem os testes passando: unitários, integração, ponta a ponta, tentativas de ataque (injeção, acesso indevido, IDOR), análise estática (SAST), auditoria de dependências e de segredos vazados. A saída real dos testes é mostrada. |
| **Transparência** | A cada fase, a IA mostra o que fez, quais arquivos mudou e por quê. A pasta `docs/` acompanha cada mudança. |
| **Design humano** | Direção visual própria, tipografia com caráter, animações com propósito, textos específicos do negócio, nada de gradiente roxo, emojis como ícone ou "Desbloqueie o poder de…". |

E o mais importante: **os requisitos, as regras de negócio e as ameaças saem específicos do tema.** Um prompt para clínica fala de prontuário e sigilo médico. Um para e-commerce fala de pagamento, estoque e fraude.

## Fases do prompt gerado

```mermaid
flowchart LR
    A[1. Documentação] -->|sua aprovação| B[2. Fundação]
    B -->|testes passam| C[3. Implementação incremental]
    C -->|testes passam| D[4. Verificação de segurança e qualidade]
    D --> E[5. Entrega]
```

1. **Documentação:** dez documentos em `docs/`, de visão geral a plano de implementação.
2. **Fundação:** estrutura do projeto, lint, variáveis de ambiente, pipeline de testes, base de rede e segurança.
3. **Implementação incremental:** uma etapa por vez, cada uma ligada a um requisito, com seus testes.
4. **Verificação final:** SAST, dependências, segredos, testes ponta a ponta, autorização por papel, TLS, acessibilidade e desempenho.
5. **Entrega:** README, guia de deploy seguro, CHANGELOG e relatório final.

## Instalação

No Claude Code (rode `claude` no terminal):

```
/plugin marketplace add Leo300609/gerador-de-prompts
/plugin install gerador-de-prompts@gerador-de-prompts
```

<details>
<summary>Instalação manual (sem plugin)</summary>

Copie a pasta da skill para as suas skills pessoais:

```bash
git clone https://github.com/Leo300609/gerador-de-prompts.git
cp -r gerador-de-prompts/skills/gerador-de-prompts ~/.claude/skills/
```

No Windows (PowerShell):

```powershell
git clone https://github.com/Leo300609/gerador-de-prompts.git
Copy-Item -Recurse gerador-de-prompts\skills\gerador-de-prompts $HOME\.claude\skills\
```
</details>

## Como usar

É só pedir com naturalidade. A skill é acionada sozinha:

```
gere um prompt para um sistema de agendamento de barbearia
```
```
cria um prompt pra uma API de controle de estoque com login de funcionários
```
```
faz um prompt pra landing page de uma clínica odontológica
```

O Claude devolve:
- uma linha com as suposições feitas (por exemplo: "assumi sistema web com painel administrativo");
- **o prompt completo em um único bloco**, pronto para copiar;
- no máximo duas sugestões de ajuste opcional.

Cole o prompt no Claude Code, no Cursor, no Lovable, no v0 ou em qualquer outra IA de código.

### Adaptação por tipo de projeto

| Tipo | Ênfase |
|---|---|
| Site institucional / landing page | Design, SEO, desempenho, segurança de formulários |
| Sistema web | Pacote completo |
| API / backend | Design de API (OpenAPI, versionamento, erros), autenticação, rate limiting |
| App mobile | Armazenamento seguro, permissões mínimas, comunicação só via HTTPS |
| Automação / script | Credenciais, logs, onde roda |

Se você pedir algo explícito, como "sem documentação, só o código", o seu pedido manda. O padrão é ponto de partida, não prisão.

## Estrutura do repositório

```
gerador-de-prompts/
├── .claude-plugin/
│   ├── plugin.json        # metadados do plugin
│   └── marketplace.json   # permite instalar via /plugin
├── skills/
│   └── gerador-de-prompts/
│       └── SKILL.md       # a skill em si
├── LICENSE
└── README.md
```

## Personalizando

A skill é um arquivo de texto em português: [`skills/gerador-de-prompts/SKILL.md`](skills/gerador-de-prompts/SKILL.md). Para mudar o padrão (sua stack favorita, um requisito que você sempre quer, um idioma diferente), edite a seção **"Modelo do prompt gerado"**. Faça um fork, ajuste e instale a partir do seu repositório.

## Combina com

**[frontend-humano](https://github.com/Leo300609/frontend-humano)**: skill irmã para criar sites com visual de estúdio de design, sem cara de IA. Use as duas juntas: o prompt define o processo, e o frontend-humano garante o visual.

## Licença

[MIT](LICENSE). Use, modifique e compartilhe à vontade.
