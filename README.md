Atue como um arquiteto de software especialista em Angular, engenharia de software, Spec-Driven Development (SDD) e desenvolvimento assistido por IA.

Seu objetivo é analisar, reorganizar e aprimorar a estrutura de documentação SDD existente neste repositório, tornando-a um padrão corporativo reutilizável entre todos os projetos front-end do time.

1. Estrutura atual

Atualmente, o repositório possui a seguinte organização:

AGENTS.md
.agents/
├── README.md
├── base/
│   ├── arquitetura-angular.md
│   └── solid.md
└── project/
    ├── comandos.md
    ├── deploy-ci.md
    ├── fluxo-contratacao.md
    ├── integracao-caronte.md
    ├── testes.md
    └── visao-geral.md

Essa documentação já possui informações relevantes e deve ser utilizada como ponto de partida.

O objetivo não é reconstruir a documentação do zero, mas evoluir sua organização, qualidade, abrangência e reutilização.

2. Premissas arquiteturais

A estrutura deve possuir três responsabilidades principais:

AGENTS.md

Ponto de entrada dos agentes de IA, responsável por orientar a navegação na documentação, estabelecer a hierarquia das instruções e direcionar o carregamento seletivo de contexto.

Deve ser conciso e não duplicar informações presentes nos demais documentos.

.agents/base/

Documentação técnica compartilhável entre todos os projetos front-end do time.

Essa pasta deve ser independente do produto e permitir distribuição, manutenção e versionamento centralizados.

Deve contemplar, quando aplicável:

- Princípios de desenvolvimento.
- Arquitetura Angular.
- Estrutura de projetos.
- Padrões e convenções de código.
- Princípios SOLID.
- Boas práticas de TypeScript e RxJS.
- Estratégias de testes.
- Segurança.
- Acessibilidade.
- Performance.
- Fluxo de desenvolvimento SDD.
- Templates reutilizáveis de especificações.

.agents/project/

Documentação exclusiva do repositório atual.

Deve contemplar, quando aplicável:

- Visão geral do produto.
- Arquitetura específica.
- Stack tecnológica e versões.
- Regras de negócio.
- Fluxos e jornadas.
- Integrações e contratos.
- Comandos de desenvolvimento.
- Deploy e CI/CD.
- Configurações e execução de testes.
- Design system.
- Restrições e exceções.
- Decisões arquiteturais.
- Especificações de funcionalidades.

3. Reorganização da documentação existente

Analise integralmente os documentos atuais, especialmente "arquitetura-angular.md" e "solid.md".

Avalie cada seção individualmente, identificando conteúdos que possam ser redistribuídos em documentos com responsabilidades mais específicas.

Por exemplo:

- Princípios arquiteturais devem pertencer à documentação de arquitetura.
- Organização de diretórios deve pertencer à documentação de estrutura de projeto.
- Convenções de nomenclatura e implementação devem pertencer aos padrões de código.
- Diretrizes gerais de testes devem pertencer à base.
- Configurações específicas de testes devem permanecer no projeto.
- Regras de negócio e integrações devem permanecer exclusivamente no projeto.

Avalie também a necessidade de organizar regras de negócio, integrações, decisões arquiteturais e especificações em subdiretórios próprios.

Não fragmente documentos desnecessariamente. A divisão deve ser motivada por responsabilidade, coesão, manutenção e eficiência de contexto.

4. Estrutura de referência

Considere os seguintes documentos como candidatos para a organização final:

AGENTS.md
.agents/
├── README.md
├── base/
│   ├── principios.md
│   ├── arquitetura.md
│   ├── estrutura-projeto.md
│   ├── padroes-codigo.md
│   ├── solid.md
│   ├── testes.md
│   ├── seguranca.md
│   ├── acessibilidade.md
│   ├── performance.md
│   ├── fluxo-desenvolvimento.md
│   └── templates/
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
└── project/
    ├── visao-geral.md
    ├── arquitetura.md
    ├── stack.md
    ├── comandos.md
    ├── deploy-ci.md
    ├── testes.md
    ├── regras-negocio/
    ├── integracoes/
    ├── decisoes/
    └── specs/

Essa estrutura é uma referência, não uma imposição. Ajuste-a conforme as necessidades identificadas na documentação existente.

5. Spec-Driven Development

Estabeleça um fluxo padronizado para o desenvolvimento de novas funcionalidades:

1. Compreensão do contexto.
2. Levantamento de requisitos.
3. Elaboração da especificação.
4. Planejamento técnico.
5. Decomposição em tarefas.
6. Implementação.
7. Validação dos critérios de aceitação.
8. Atualização da documentação afetada.

Utilize GitHub Spec Kit e OpenSpec como referências conceituais, sem criar dependência obrigatória desses frameworks.

Diferencie documentação permanente do projeto de especificações relacionadas a novas funcionalidades ou alterações.

Adapte a profundidade do fluxo SDD à complexidade da demanda, evitando burocracia para correções simples.

6. Diretrizes obrigatórias

- Preserve as informações, decisões e padrões existentes.
- Aplique responsabilidade única, coesão, baixo acoplamento e DRY à própria documentação.
- Evite duplicações e contradições.
- Estabeleça uma fonte única de verdade para cada informação.
- Utilize referências cruzadas entre documentos.
- Não invente regras de negócio ou padrões técnicos do time.
- Diferencie padrões obrigatórios de recomendações.
- Considere a coexistência de projetos Angular legados e modernos.
- Não imponha recursos incompatíveis com a versão utilizada pelo projeto.
- Documente explicitamente as exceções aos padrões globais.
- Priorize o carregamento seletivo de contexto pelos agentes.
- Mantenha a documentação em português.
- Utilize nomes de arquivos em kebab-case, sem acentuação.
- Não crie documentos vazios ou genéricos apenas para preencher a estrutura.
- Não inclua credenciais, tokens ou informações sensíveis.
- Não altere código-fonte, dependências ou configurações da aplicação.

7. Etapas de execução

Etapa 1 — Diagnóstico

Analise a documentação existente e consulte o código-fonte e as configurações do repositório quando necessário para validar informações.

Identifique:

- Responsabilidades de cada documento.
- Conteúdos duplicados.
- Informações desatualizadas.
- Documentos com múltiplas responsabilidades.
- Lacunas de documentação.
- Conteúdos compartilháveis.
- Conteúdos específicos do projeto.
- Divergências entre documentação e implementação.

Etapa 2 — Proposta

Apresente:

- Nova árvore de diretórios.
- Responsabilidade de cada documento.
- Mapeamento dos conteúdos existentes para a nova estrutura.
- Justificativas para divisões, consolidações e renomeações.
- Estratégia de navegação e carregamento de contexto.
- Hierarquia entre instruções globais e específicas.
- Lacunas que dependem de validação humana.

Aguarde minha aprovação antes de realizar alterações.

Etapa 3 — Implementação

Após aprovação:

- Reorganize a documentação.
- Redistribua os conteúdos existentes.
- Consolide informações duplicadas.
- Atualize referências internas.
- Aprimore o AGENTS.md.
- Atualize o README.md da pasta .agents.
- Crie os templates SDD necessários.
- Preserve exemplos e justificativas técnicas relevantes.

Etapa 4 — Validação

Garanta que:

- A pasta base possa ser compartilhada entre diferentes repositórios.
- A pasta project contenha somente informações específicas do produto.
- Nenhuma diretriz existente tenha sido perdida.
- Não existam referências quebradas.
- Não existam duplicações desnecessárias.
- Os agentes consigam localizar informações sem carregar toda a documentação.
- O fluxo SDD esteja claramente definido.
- A documentação seja independente da ferramenta de IA utilizada.

Ao finalizar, apresente um resumo das alterações, decisões tomadas, pendências e recomendações de evolução.

O resultado esperado é uma estrutura corporativa de governança técnica e Spec-Driven Development, reutilizável, modular, escalável e de fácil manutenção entre todos os projetos front-end do time.