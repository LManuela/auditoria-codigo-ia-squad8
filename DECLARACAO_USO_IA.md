# Declaração de Uso de Inteligência Artificial — Squad 8

**Trabalho:** Auditoria de Código Gerado por Inteligência Artificial: Uma Análise de Problemas de Qualidade e Segurança  
**Instituição:** Universidade Federal do Pampa (UNIPAMPA)  
**Equipe:** Squad 8  

## 1. Identificação da ferramenta e finalidade

Durante o desenvolvimento deste Mapeamento Sistemático da Literatura (MSL), os pesquisadores utilizaram o **ChatGPT, da OpenAI, com o modelo GPT-6**, a partir de 15 de outubro de 2026.

A ferramenta foi empregada como apoio em três atividades principais:

- Triagem preliminar dos registros bibliográficos e elaboração de sugestões de classificação e justificativa.
- Organização e consolidação das planilhas de pesquisa, padronização de tabelas e identificação de inconsistências.
- Estruturação, revisão gramatical e reformulação de trechos do artigo científico.

O objetivo do uso foi auxiliar a organização e a análise preliminar de informações, mantendo a avaliação e a tomada de decisões sob responsabilidade dos pesquisadores.

## 2. Modelo, acesso e configurações

A ferramenta foi utilizada por meio da interface de conversação do **ChatGPT Plus**, com as seguintes características:

| Configuração | Informação registrada |
|---|---|
| Ferramenta | ChatGPT — OpenAI |
| Modelo | GPT-6 |
| Plano de acesso | ChatGPT Plus |
| Esforço de raciocínio | Alto (High) |
| Início da utilização | 15/10/2026 |
| Busca bibliográfica | 20/10/2026 |
| Temperatura | Não configurada manualmente; valor não disponível |
| Top-p | Não configurado manualmente; valor não disponível |
| Limite máximo de tokens | Não configurado manualmente; valor não disponível |
| API | Não foram realizadas chamadas próprias à API |

Por se tratar da interface comercial do ChatGPT, alguns parâmetros internos não estavam acessíveis aos pesquisadores, impossibilitando seu registro exato.

A seleção do modelo e do nível de raciocínio buscou apoiar atividades que exigiam interpretação de critérios de elegibilidade, análise textual e organização de informações.

## 3. Materiais fornecidos como contexto

Para contextualizar a ferramenta e orientar a classificação dos registros, foram fornecidos:

- **Planilha de registros bibliográficos:** contendo os estudos submetidos à triagem.
- **Critérios de elegibilidade:** utilizados para orientar a seleção e a exclusão dos estudos.
- **Definições das classificações:** Manter, Excluir e Dúvida.
- **Versão preliminar do artigo:** contendo os objetivos, o escopo e as etapas da pesquisa já desenvolvidas, permitindo contextualizar a IA sobre o trabalho em andamento.

Não foram utilizados arquivos específicos de configuração de agentes, como `CLAUDE.md` ou `AGENTS.md`, nem desenvolvidos agentes autônomos para executar a pesquisa.

Os materiais foram fornecidos durante as interações com a ferramenta, sem implementação de um sistema próprio de processamento por API.

## 4. Procedimento de triagem assistida por IA

Na triagem inicial, o ChatGPT recebeu instruções para analisar os registros sob a perspectiva de um especialista em **Engenharia de Software, com ênfase em Verificação e Validação (V&V)**.

A ferramenta foi orientada a considerar os critérios de inclusão e exclusão estabelecidos pelos pesquisadores e a sugerir uma classificação para cada estudo.

As classificações adotadas foram:

- **Manter:** registro considerado pertinente aos critérios de elegibilidade.
- **Excluir:** registro considerado incompatível com os critérios estabelecidos.
- **Dúvida:** registro com informações insuficientes para uma decisão segura, demandando verificação complementar.

A abordagem inicial foi caracterizada como **zero-shot prompting**, considerando que as instruções descreviam os critérios e as categorias, sem apresentar exemplos previamente resolvidos como demonstração.

As respostas produzidas pelo modelo foram tratadas como sugestões preliminares. Os pesquisadores revisaram as classificações, analisaram as justificativas e estabeleceram as decisões finais por consenso.

As planilhas de triagem disponibilizadas no repositório preservam o registro das etapas de seleção e das decisões adotadas.

## 5. Revisão humana e responsabilidade

A utilização da Inteligência Artificial não substituiu o julgamento dos pesquisadores.

A equipe permaneceu responsável por:

- Definir e aplicar os critérios de elegibilidade.
- Revisar as classificações sugeridas pela IA.
- Examinar as evidências dos estudos selecionados.
- Validar as informações organizadas nas planilhas.
- Interpretar os resultados e formular as conclusões.
- Conferir a precisão das referências e do texto científico.

As decisões finais de seleção e classificação dos estudos foram estabelecidas pelos pesquisadores, conforme documentado nas planilhas e no artigo.

## 6. Limitações e reprodutibilidade

A utilização do ChatGPT apresenta limitações relevantes para a reprodução do procedimento:

**Parâmetros não observáveis:** os valores efetivos de temperatura, top-p e limite máximo de tokens não estavam disponíveis para registro.

**Não determinismo:** novas interações com o modelo podem produzir respostas diferentes, mesmo quando recebem instruções semelhantes. Não foi realizada avaliação sistemática da estabilidade das respostas.

**Atualização do modelo:** por se tratar de uma ferramenta comercial, mudanças na implementação e no comportamento do modelo podem afetar a reprodução das classificações.

**Possível contaminação dos dados de treinamento:** não é possível descartar que o modelo tenha tido contato prévio com parte das publicações ou informações relacionadas ao tema, o que limita a independência de suas sugestões.

**Validação humana:** as sugestões da IA foram revisadas pelos pesquisadores, mas não foi conduzido um experimento independente de comparação entre classificações humanas e classificações do modelo. Portanto, não foi calculada uma medida de concordância humano–modelo.

Como o trabalho consiste em um Mapeamento Sistemático da Literatura, não foram executados experimentos próprios de geração de código, benchmarks de desempenho de LLMs ou comparações quantitativas entre diferentes modelos. Os itens de relato relacionados a esses experimentos não se aplicam ao procedimento realizado.

A disponibilização das planilhas e dos registros bibliográficos permite verificar as decisões e os resultados consolidados da pesquisa, mas não garante a reprodução exata das respostas do ChatGPT.

## 7. Considerações finais

O uso da Inteligência Artificial nesta pesquisa teve caráter **metodológico auxiliar, organizacional e textual**.

A interpretação das evidências, as decisões de inclusão e exclusão, a classificação dos estudos e as conclusões do artigo permaneceram sob responsabilidade dos pesquisadores.
