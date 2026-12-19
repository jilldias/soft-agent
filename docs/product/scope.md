# Escopo do Produto — Soft-Agent

## 1. Objetivo

Definir o que está incluído no MVP, o que permanece fora dele e quais limites operacionais devem ser respeitados.

## 2. Escopo geral

O Soft-Agent é uma extensão VS Code com chat lateral e um backend opcionalmente local ou remoto.

### Extensão VS Code

Responsável pela interface, identificação do workspace e eventos, leitura controlada de arquivos, proteção de dados sensíveis e apresentação dos resultados.

### Backend

Responsável pela orquestração das análises, integração com provedores de IA e aplicação das regras pedagógicas.

## 3. Escopo do MVP

Incluídas:

1. identificação automática do projeto aberto e confirmação do cadastro;
2. autorização explícita de acesso ao workspace;
3. análise manual do arquivo Java aberto;
4. consulta controlada de arquivos relacionados;
5. consulta a documentos existentes como contexto temporário;
6. análise automática por eventos configuráveis;
7. monitoramento periódico configurável;
8. níveis consultivo, assistido e de refatoração assistida;
9. configuração do nível de explicação;
10. explicações com evidências, alternativas e trade-offs;
11. reconhecimento de boas práticas;
12. distinção entre problemas objetivos e sugestões de estilo;
13. proposta de refatoração como diff revisável;
14. execução autorizada de testes existentes;
15. configuração do endereço do backend;
16. integração concreta inicial com a API da OpenAI;
17. chave de API individual;
18. análise local parcial em caso de indisponibilidade do backend ou da IA;
19. proteção contra transmissão de arquivos sensíveis;
20. histórico local aplicável ao MVP.

## 4. Funcionalidades excluídas

Não integram o MVP:

- memória persistente de projetos, decisões ou conversas;
- histórico completo entre sessões;
- perfil persistente de aprendizagem;
- acompanhamento histórico da evolução do desenvolvedor;
- relatórios periódicos históricos de qualidade;
- gerenciamento estruturado de requisitos e tarefas;
- criação e gerenciamento de UML;
- dashboard web;
- interface CLI;
- suporte a linguagens além de Java;
- aplicação automática de código;
- commits automáticos;
- execução arbitrária de comandos;
- implementação obrigatória de outros provedores de IA;
- implementação obrigatória de modelos locais.

## 5. Limites de autonomia

- **Consultivo:** explicar, identificar problemas e questionar decisões.
- **Assistido:** apresentar exemplos, pseudocódigo e soluções parciais.
- **Refatoração assistida:** preparar alterações para revisão e aprovação.

Nenhum modo autoriza alterações ou comandos sem ação humana explícita.

## 6. Limites operacionais

- O foco inicial é o arquivo aberto.
- Outros arquivos só podem ser consultados quando necessários.
- Não haverá varredura irrestrita do projeto por padrão.
- Toda transmissão externa de código exige autorização por sessão ou projeto.
- O conteúdo exato deve ser mostrado antes de cada envio externo.
- `.env`, credenciais, chaves e diretórios de dependências devem ser protegidos.
- Todo comando ou teste exige autorização antes da execução.
- O usuário poderá revogar autorizações.
- Análises locais dependem das capacidades efetivamente implementadas.

## 7. Premissas e restrições

- O MVP suporta Java, incluindo Java SE, Spring Boot e tecnologias corporativas Java.
- Maven, Gradle, JUnit, Mockito, Hibernate, Spring Data JPA, Checkstyle, PMD, SpotBugs e JavaParser são ferramentas relevantes a avaliar, não decisões definitivas.
- Framework backend, banco de dados, protocolo de comunicação, autenticação, implantação e ferramentas Java definitivas são pendências arquiteturais.
- Não serão assumidas como aprovadas tecnologias mencionadas apenas em documentos preliminares.

## 8. Evoluções futuras

Ampliações podem incluir novos provedores, modelos locais, suporte a outras linguagens, interfaces adicionais e recursos históricos. Essas possibilidades não são entregas do MVP.

## 9. Critério de conclusão do MVP

O MVP será funcional quando permitir identificar e autorizar um projeto Java, analisar seu arquivo aberto e contexto relacionado, consultar documentação temporária, fornecer orientação pedagógica adaptativa, preparar diffs revisáveis e restringir comandos e transmissões a ações autorizadas.
