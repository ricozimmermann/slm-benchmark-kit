# slm-benchmark-kit

Idiomas / Languages:
- Portugues (este arquivo): `README.md`
- English: `README.en.md`
- Espanol: `README.es.md`

Framework reutilizavel para benchmark de SLMs (Small Language Models).

Objetivo:
- permitir que cada pessoa configure e execute seus proprios experimentos;
- documentar o protocolo e os parametros para facilitar comparacoes;
- suportar multiplos projetos com o mesmo protocolo;
- produzir analise estatistica real (Welch t-test com tamanho de efeito, OLS robusto por item, IC bootstrap).

## 1. Estrategia metodologica

Este projeto ja incorpora melhorias essenciais de benchmark:
- random seed fixa para controlar a randomizacao da ordem de trials;
- repeticoes por combinacao de parametros;
- split de avaliacao explicito (`eval_split`) para separar tuning e teste;
- avaliacao opcional por multiplos juizes, com agregacao por mediana;
- analise estatistica com scipy/statsmodels (sem p-value heuristico).

As respostas e pontuacoes podem variar entre execucoes, mesmo com a mesma configuracao. A seed controla a ordem dos trials, nao garante respostas identicas dos modelos. O objetivo e permitir que outras pessoas reutilizem o pipeline e descrevam claramente as escolhas do proprio experimento.

## 2. Instalacao

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate  # Windows
pip install -e .
```

## 2.1 Onboarding rapido (ordem recomendada)

Se for sua primeira vez no projeto, siga esta ordem:

1. Rode um smoke test local para validar ambiente e Ollama:

```bash
python scripts/run_benchmark.py --config configs/benchmark_local_smoke.yaml --check-local
```

2. Rode o benchmark completo (ou o seu config customizado):

```bash
python scripts/run_benchmark.py --config configs/benchmark_ollama.yaml
```

3. Gere o relatorio estatistico:

```bash
python scripts/analyze_results.py --input results/raw_benchmark.jsonl --output results/report.md
```

4. (Opcional) Prepare avaliacao humana cega:

```bash
python scripts/prepare_human_eval.py --input results/raw_benchmark.jsonl --assignment results/human_assignment.csv --key results/human_key_private.csv --evaluators eval01 eval02 eval03 --sample-size 120 --overlap-rate 0.25
```

5. (Opcional) Gere concordancia entre avaliadores:

```bash
python scripts/agreement_report.py --input results/human_assignment_scored.csv --key results/human_key_private.csv --output results/human_agreement.md
```

## 2.2 Configure seu proprio experimento

Use um YAML proprio em `configs/` para manter cada experimento identificado e evitar sobrescrever os arquivos de exemplo. Comece copiando `configs/benchmark_ollama.yaml` e ajuste os campos abaixo:

- `models`: nomes exatos dos modelos de geracao instalados no Ollama;
- `judges`: use `type: heuristic` para o juiz heuristico e/ou `type: ollama_judge` com `model` e `name` para um juiz LLM;
- `temperatures`, `top_p`, `top_k` e `repetitions`: definem as combinacoes avaliadas;
- `dataset_path` e `eval_split`: selecionam o dataset e o split (`train`, `dev`, `test` ou `all`);
- `output_path`: escolha um caminho exclusivo para os resultados dessa execucao.

Exemplo minimo:

```yaml
random_seed: 42
base_url: "http://localhost:11434"
models:
  - "qwen2.5-coder:1.5b"
temperatures: [0.0, 0.3]
top_p: [0.9]
top_k: [40]
repetitions: 2
max_tokens: 220
timeout_seconds: 120
dataset_path: "datasets/slm_tasks_ptbr.jsonl"
eval_split: "test"
output_path: "results/experiments/meu-experimento/raw_benchmark.jsonl"
judges:
  - type: "heuristic"
  - type: "ollama_judge"
    model: "gemma2:2b"
    name: "gemma2_judge"
```

Baixe no Ollama todos os modelos listados em `models` e todos os `model` dos juizes LLM. Por exemplo:

```bash
ollama pull qwen2.5-coder:1.5b
ollama pull gemma2:2b
```

O servidor Ollama precisa estar ativo no endereco definido em `base_url`. `ollama pull` instala os modelos no Ollama; a opcao `--check-local` apenas verifica a conexao e avisa sobre modelos ausentes. Para avaliacao humana cega, nao compartilhe `human_key_private.csv` enquanto a coleta de avaliacoes estiver em andamento.

Depois, salve o YAML como `configs/meu_experimento.yaml` e execute:

```bash
python scripts/run_benchmark.py --config configs/meu_experimento.yaml --check-local
python scripts/analyze_results.py --input results/experiments/meu-experimento/raw_benchmark.jsonl --output results/experiments/meu-experimento/report.md
```

`--check-local` verifica a conexao com Ollama e avisa sobre modelos ausentes; ele nao baixa modelos. O numero de trials e, em geral, o produto entre modelos, itens do split, valores de temperatura, `top_p`, `top_k` e repeticoes. O campo opcional `trial_limit` limita a quantidade executada.

Para interpretar e comparar experimentos, preserve junto aos resultados o YAML utilizado e registre o commit do codigo, as versoes/tags dos modelos, a versao do Ollama e o hardware. Isso documenta o protocolo, mas nao garante respostas ou pontuacoes identicas em outra maquina ou execucao.

Os comandos opcionais de avaliacao humana do onboarding usam os caminhos padrao. Ao usa-los com um YAML proprio, aponte `--input` para o arquivo definido em `output_path` e escolha nomes exclusivos para os outros artefatos. Mantenha o arquivo `human_key_private.csv` privado enquanto a avaliacao cega estiver em andamento.

## 2.3 Execucao com Docker (Ollama + benchmark)

Pre-requisitos:
- Docker Desktop instalado e ativo.

Arquivos adicionados para este fluxo:
- `Dockerfile`
- `docker-compose.yml`
- `configs/benchmark_ollama_docker.yaml`
- `scripts/docker_pull_models.py`

Passo a passo:

1. Suba o servidor Ollama em container:

```bash
docker compose up -d ollama
```

2. Baixe os modelos necessarios (benchmark + juizes):

```bash
docker compose run --rm ollama-pull
```

Modelos padrao puxados:
- deepseek-coder:1.3b
- qwen2.5-coder:1.5b
- gemma2:2b
- codellama:7b

O servico `ollama-pull` tem uma lista propria de modelos. Se alterar modelos ou juizes em `configs/benchmark_ollama_docker.yaml`, baixe tambem todos os nomes correspondentes. Exemplo:

```bash
docker compose run --rm -e OLLAMA_MODELS="qwen2.5-coder:3b,phi3:mini,gemma2:2b" ollama-pull
```

3. Execute o benchmark no container da aplicacao:

```bash
docker compose run --rm benchmark
```

Resultado bruto esperado:
- `results/raw_benchmark_docker.jsonl`

4. Gere o relatorio estatistico em container:

```bash
docker compose run --rm analysis
```

Saida esperada:
- `results/report_docker.md`

5. Encerrar ambiente quando terminar:

```bash
docker compose down
```

Observacoes:
- O volume `ollama_data` preserva os modelos entre execucoes.
- O servico `benchmark` usa `configs/benchmark_ollama_docker.yaml`, com `base_url` apontando para `http://ollama:11434`.
- A pasta local `results/` e montada no container para manter os artefatos no host.
- A configuracao Docker e um perfil de exemplo separado da configuracao local. Atualmente, elas especificam modelos e juizes diferentes; para comparar ou repetir um mesmo protocolo, alinhe os dois arquivos YAML e a lista `OLLAMA_MODELS`.

## 3. Rodar benchmark

Comando principal (detalhado no onboarding 2.1):
- `python scripts/run_benchmark.py --config configs/benchmark_ollama.yaml`

### 3.1 Teste local rapido (SLM em Ollama)

Use a configuracao smoke para validar pipeline localmente com poucas amostras e comparar dois modelos em escala reduzida:

```bash
python scripts/run_benchmark.py --config configs/benchmark_local_smoke.yaml --check-local
```

Isso faz:
- checagem de conectividade com Ollama local;
- aviso se o modelo configurado nao estiver baixado;
- execucao com `trial_limit` pequeno para teste rapido.

Resultado bruto (JSONL):
- `results/raw_benchmark_local_smoke.jsonl`

## 4. Gerar relatorio

Comando principal (detalhado no onboarding 2.1):
- `python scripts/analyze_results.py --input results/raw_benchmark.jsonl --output results/report.md`

## 5. Arquitetura do projeto (didatica)

### 5.1 Mapa visual do fluxo

```text
datasets/*.jsonl
	 -> configs/*.yaml
	 -> scripts/run_benchmark.py
	 -> src/slm_benchmark/runner.py
	 -> results/raw_benchmark*.jsonl
	 -> scripts/analyze_results.py
	 -> src/slm_benchmark/analysis.py
	 -> results/report.md

Opcional (avaliacao humana):
results/raw_benchmark*.jsonl
	 -> scripts/prepare_human_eval.py
	 -> results/human_assignment.csv + results/human_key_private.csv
	 -> (avaliadores preenchem scores)
	 -> scripts/agreement_report.py
	 -> results/human_agreement.md
```

### 5.2 Pasta por pasta

- `configs/`
	- Papel: definir o experimento sem alterar codigo.
	- `benchmark_local_smoke.yaml`: validacao rapida (poucas combinacoes, `trial_limit` baixo).
	- `benchmark_ollama.yaml`: benchmark principal (mais modelos/parametros e multi-judge).
	- Campos principais: `models`, `temperatures`, `top_p`, `top_k`, `repetitions`, `dataset_path`, `eval_split`, `output_path`, `judges`.

- `datasets/`
	- Papel: fonte de tarefas em JSONL (uma tarefa por linha).
	- `slm_tasks_ptbr.jsonl`: dataset inicial estratificado em 5 familias.
	- Schema pratico por item: `id`, `split`, `task_type`, `difficulty`, `prompt`, `reference`.

- `scripts/`
	- Papel: interface CLI para operar o pipeline ponta a ponta.
	- `run_benchmark.py`: carrega config, opcionalmente checa Ollama local, executa trials e salva JSONL bruto.
	- `analyze_results.py`: roda analise estatistica e gera markdown de resultados.
	- `prepare_human_eval.py`: cria pacote cego para anotacao humana com overlap controlado.
	- `agreement_report.py`: mede concordancia entre avaliadores (correlacoes + kappa ponderado).

- `src/slm_benchmark/`
	- Papel: nucleo de logica do benchmark.
	- `config.py`: parse/validacao de YAML em `BenchmarkConfig`.
	- `dataset.py`: leitura robusta de dataset JSONL para objetos `DatasetItem`.
	- `clients.py`: cliente Ollama (healthcheck, listagem de modelos, geracao de resposta).
	- `judges.py`: avaliadores automaticos (heuristico e judge por LLM via Ollama).
	- `runner.py`: gera combinacoes de trial, randomiza ordem, executa, agrega score por mediana, persiste resultados.
	- `analysis.py`: resumo por modelo com metricas operacionais, IC bootstrap, Welch t-test com Cohen's d e regressao OLS robusta por item.
	- `human_eval.py`: amostragem estratificada e distribuicao de tarefas cegas para humanos.
	- `agreement.py`: relatorio de concordancia interavaliador.

- `results/`
	- Papel: artefatos gerados pela execucao.
	- Tipicos: `raw_benchmark*.jsonl`, `report.md`, `human_assignment.csv`, `human_agreement.md`.
	- Boa pratica: criar subpastas por release (`results/release-vX.Y.Z/`).

- `docs/`
	- Papel: governanca metodologica.
	- `human_eval_rubric.pt-br.md`: criterios de scoring humano (0 a 10 por dimensao).
	- `metodologia_estatistica.pt-br.md`: definicao formal da metodologia estatistica (IC bootstrap, Welch, Cohen's d, OLS robusto e metricas de confiabilidade).
	- `release_protocol.pt-br.md`: checklist cientifico para releases reproduziveis.

- `templates/`
	- Papel: padrao de comunicacao tecnica/cientifica.
	- `report_template.md`: template de relatorio tecnico.
	- `paper_outline.md`: estrutura-base para artigo.

- Arquivos de raiz
	- `README.md`: guia operacional do projeto.
	- `pyproject.toml`: empacotamento Python + dependencias.
	- `VERSION` e `CHANGELOG.md`: controle de versao e historico.
	- `LICENSE`: licenciamento.

### 5.3 Como os modulos se conectam internamente

1. `scripts/run_benchmark.py` chama `load_config` (`config.py`).
2. `runner.py` chama `load_jsonl_dataset` (`dataset.py`) e monta os trials.
3. Cada trial usa `OllamaClient.generate` (`clients.py`).
4. A resposta e avaliada por `build_judges` (`judges.py`) e agregada por mediana.
5. O resultado vai para JSONL em `results/`.
6. `scripts/analyze_results.py` chama `analysis.py` para estatistica e gera markdown.
7. Se houver avaliacao humana, `human_eval.py` e `agreement.py` fecham o ciclo.

## 6. Fluxo de contribuicao e novas funcionalidades

Para evoluir um repositorio que ja existe, use o fluxo de branch de funcionalidade + Pull Request:

```bash
git checkout -b feat/nome-da-funcionalidade
# implemente a mudanca e rode os testes necessarios
git add .
git commit -m "feat: descricao curta da funcionalidade"
git push -u origin feat/nome-da-funcionalidade
```

Depois, abra um Pull Request no GitHub para revisar e integrar na `main`.

Checklist recomendado antes do PR:
1. rodar smoke test local (`configs/benchmark_local_smoke.yaml`);
2. atualizar `CHANGELOG.md` quando houver mudanca relevante;
3. validar se `VERSION` precisa ser incrementada para release.

## 7. Dataset estratificado

Este projeto ja inclui um dataset inicial com 40 tarefas estratificadas em 5 familias:
- code_explanation
- bug_detection
- refactoring
- test_generation
- security_performance

Para protocolo academico 0.2.0, o dataset possui split materializado em cada item:
- `train`: 24 tarefas
- `dev`: 8 tarefas
- `test`: 8 tarefas

Arquivo:
- datasets/slm_tasks_ptbr.jsonl

## 8. Avaliacao humana cega

Os comandos de preparo e concordancia ja estao no onboarding 2.1 (passos 4 e 5).

Rubrica:
- docs/human_eval_rubric.pt-br.md

### 8.1 Validacoes de entrada (atual)

O fluxo de avaliacao humana agora falha cedo com mensagem clara quando:
- `--evaluators` esta vazio;
- `--sample-size` e menor ou igual a zero;
- `--overlap-rate` esta fora do intervalo `[0, 1]`;
- o JSONL de entrada nao possui linhas com `valid_response = true`.

## 9. Protocolo de release cientifico

Versionamento e governanca metodologica:
- VERSION
- CHANGELOG.md
- docs/release_protocol.pt-br.md

Templates para divulgacao:
- templates/report_template.md
- templates/paper_outline.md

## 10. Autoria e uso de IA

A ideia, a arquitetura do projeto e a metodologia de benchmark foram concebidas e elaboradas pelo autor.
O codigo-fonte foi escrito com assistencia de inteligencia artificial (GitHub Copilot / Claude), sob supervisao e revisao continua do autor.

Todo conteudo gerado por IA foi revisado, validado e adaptado antes de ser incorporado ao projeto.
