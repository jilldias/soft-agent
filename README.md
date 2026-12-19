# Soft-Agent

O **Soft-Agent** é um projeto open source de agente de Inteligência Artificial integrado ao Visual Studio Code. Seu foco é mentoria de Engenharia de Software e melhoria da qualidade de código Java.

> O agente não deve desenvolver o software por mim; deve me ensinar a desenvolver o software.

## Problema

Ferramentas de IA podem gerar código rapidamente, mas respostas sem evidências ou explicação podem reduzir a compreensão do problema e a autonomia do desenvolvedor.

## Objetivo e proposta de valor

O Soft-Agent acompanha o ciclo de desenvolvimento por meio de uma extensão com chat lateral e um backend híbrido. Ele ajuda o desenvolvedor a compreender código, projetar soluções, implementar com supervisão, depurar, testar e refatorar software Java.

O produto estimula pensamento crítico e decisões fundamentadas. Nenhuma alteração ou execução é aplicada automaticamente sem autorização.

## Público-alvo

Desenvolvedores iniciantes e intermediários que trabalham com Java, incluindo Java SE, Spring Boot e tecnologias corporativas Java.

## Princípios fundamentais

- **Ensino antes da execução:** explicar conceitos e alternativas.
- **Autonomia:** preservar as decisões e o controle do desenvolvedor.
- **Evidência:** fundamentar recomendações no código e em fontes verificáveis.
- **Senso crítico:** distinguir problemas objetivos de opiniões e estilo.
- **Controle de dados:** solicitar autorização antes de transmitir código ou executar operações.
- **Revisabilidade:** preparar alterações como diffs aceitos ou rejeitados pelo desenvolvedor.

## Funcionalidades do MVP

- Chat lateral na extensão VS Code.
- Identificação automática do projeto e confirmação explícita do cadastro.
- Análise manual do arquivo aberto e consulta controlada de arquivos relacionados.
- Consulta contextual a documentos existentes.
- Análise automática orientada a eventos configuráveis.
- Modos consultivo, assistido e de refatoração assistida.
- Explicações pedagógicas e reconhecimento de boas práticas.
- Recomendações com evidências, alternativas e trade-offs.
- Diffs revisáveis e execução autorizada de testes existentes.
- Configuração do backend e da chave individual de API.
- Análise local parcial quando o backend ou a IA estiver indisponível.

## Evoluções futuras

Memória persistente, histórico entre sessões, perfil de aprendizagem persistente, dashboard web, CLI, suporte a outras linguagens e integração obrigatória com múltiplos provedores ou modelos locais não integram o MVP.

## Arquitetura conceitual

```text
Desenvolvedor -> Extensão VS Code -> Backend local ou remoto
                                      |
                                      -> Análises locais
                                      -> Provedor de IA
```

A extensão identifica eventos, protege dados, controla o workspace e apresenta resultados. O backend orquestra análises e integra provedores de IA. Frameworks, protocolos, persistência, autenticação e ferramentas Java definitivas permanecem pendentes de arquitetura.

## Estado do projeto

Em fase de concepção e especificação documental. O conteúdo atual não representa uma implementação do software.

## Documentação

- [Visão do produto](docs/product/vision.md)
- [Escopo do MVP](docs/product/scope.md)
- [Especificação central do MVP](docs/requirements/MVP-SPECIFICATION.md)
- [Roadmap](docs/development/roadmap.md)

## Referências teóricas

O Soft-Agent considera como referências importantes conceitos associados a Robert C. Martin, especialmente Clean Code, SOLID e Clean Architecture, além da documentação oficial das tecnologias analisadas e de diferentes perspectivas da Engenharia de Software.
