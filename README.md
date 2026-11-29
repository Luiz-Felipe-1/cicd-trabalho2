# cicd-trabalho2

[![CI Pipeline Basico](https://github.com/Luiz-Felipe-1/cicd-trabalho2/actions/workflows/ci.yml/badge.svg)](https://github.com/Luiz-Felipe-1/cicd-trabalho2/actions/workflows/ci.yml)

Trabalho 2 de **Continuous Integration and Continuous Delivery** (MBA CLC & DevOps, turma 17): um pipeline de CI simples no **GitHub Actions**, mais o playbook **Ansible** usado na leitura do caso. Este repositório mostra o pipeline passando, falhando de propósito e voltando ao normal, e explica como repetir o experimento.

**Grupo 2:** Luiz Felipe de Castro Saes, Marcos Foresti Cavali e Marcos Vinicius Franco Romualdo.

## O que tem aqui

```
.
├── .github/workflows/ci.yml   # o pipeline (GitHub Actions)
├── relatorio/                 # o trabalho em PDF
├── exemplos/                  # os CI usados (sucesso, falha, restaurado), com explicação
├── ansible/create_bucket.yml  # playbook da Aula 4, só para leitura no relatório
└── README.md
```

## Como o pipeline funciona

O arquivo [`.github/workflows/ci.yml`](.github/workflows/ci.yml) roda a cada push na branch `main`:

| Bloco | O que faz | Neste arquivo |
|---|---|---|
| `name` | Nome do pipeline na aba Actions | `CI Pipeline Basico` |
| `on` | Gatilho: quando roda | push na `main` |
| `runs-on` | Máquina onde roda (um Linux virtual descartável) | `ubuntu-latest` |
| `steps` | Passos em ordem. `uses` usa uma peça pronta e `run` executa comandos | checkout, listar arquivos, rodar testes |

Se um passo falha, os seguintes não rodam e o pipeline fica vermelho. É isso que impede código com erro de seguir adiante.

## Relatório

O trabalho completo (conceitos, pipeline, leitura do playbook e estudo de caso da fintech) está em PDF na pasta [`relatorio/`](relatorio/trabalho2-cicd-github-actions-ansible%20-%20Grupo%202.pdf).

## Exemplos de CI

A pasta [`exemplos/`](exemplos/) reúne os arquivos usados no experimento (sucesso, falha com `exit 1` e restaurado), com a explicação de por que cada um dá verde ou vermelho.

## O que rodou (histórico)

O histórico de commits e da aba [Actions](https://github.com/Luiz-Felipe-1/cicd-trabalho2/actions) conta a história do experimento:

| Run | Commit | Resultado |
|---|---|---|
| 1 | `ci: adiciona pipeline basico do Trabalho 2` | [verde](https://github.com/Luiz-Felipe-1/cicd-trabalho2/actions/runs/46289911448) |
| 2 | `test: quebra o pipeline de proposito (exit 1)` | [vermelho](https://github.com/Luiz-Felipe-1/cicd-trabalho2/actions/runs/46293539720) |
| 3 | `fix: restaura o passo Rodar testes` | [verde](https://github.com/Luiz-Felipe-1/cicd-trabalho2/actions/runs/46293594642) |

Dentro de cada run, abra o job `build-and-test` para ver os passos. No run vermelho, o passo "Rodar testes" falha e o pipeline para ali.

## Como reproduzir

Você precisa de uma conta no GitHub. Não precisa instalar nada.

1. **Crie um repositório novo** (ou faça fork deste). Em um fork, abra a aba **Actions** e habilite os workflows, porque o GitHub os desativa em forks por padrão.
2. **Crie o arquivo** `.github/workflows/ci.yml` com o conteúdo abaixo e faça commit direto na `main`:

   ```yaml
   name: CI Pipeline Basico
   on:
     push:
       branches: [ "main" ]
   jobs:
     build-and-test:
       runs-on: ubuntu-latest
       steps:
         - name: Checkout do codigo
           uses: actions/checkout@v4
         - name: Verificar estrutura de arquivos
           run: |
             echo "Iniciando pipeline..."
             ls -la
         - name: Rodar testes
           run: echo "Testes concluidos com sucesso!"
   ```

3. **Veja ficar verde:** abra a aba **Actions**, entre na execução e no job `build-and-test`. Os três passos aparecem com visto verde.
4. **Quebre de propósito:** edite o passo "Rodar testes", troque o comando por `exit 1` e faça commit. A execução fica vermelha e o passo que falhou fica marcado.
5. **Conserte:** volte o comando para `echo "Testes concluidos com sucesso!"`, faça commit e confirme que voltou ao verde.

### Pela linha de comando (opcional)

Com o [GitHub CLI](https://cli.github.com/) (`gh`) instalado e logado:

```bash
gh repo create meu-cicd --public --clone && cd meu-cicd
mkdir -p .github/workflows
# crie .github/workflows/ci.yml com o conteúdo acima
git add . && git commit -m "ci: pipeline basico" && git push -u origin main
gh run list          # lista as execuções
gh run view -v       # mostra os passos da última (peça o ID da execução se pedir)
```

### Simular na sua máquina (opcional)

Os comandos do pipeline são simples e você pode rodá-los à mão para ver a saída:

```bash
echo "Iniciando pipeline..."
ls -la
echo "Testes concluidos com sucesso!"
```

Para rodar o workflow inteiro localmente existe a ferramenta [act](https://github.com/nektos/act), que usa Docker. Ela não foi usada neste trabalho.

## Playbook Ansible (opcional)

O arquivo [`ansible/create_bucket.yml`](ansible/create_bucket.yml) é o playbook da Aula 4 usado no relatório **apenas para leitura**: o trabalho pede para entender o que um playbook faz, não para rodá-lo. **Você não precisa de conta AWS nem de credenciais para este trabalho.** Ele também não é executado pelo pipeline. A parte abaixo é só para quem tiver curiosidade. Cria um bucket S3 na AWS com versionamento e acesso público bloqueado, e serve para observar dois conceitos: **estado desejado** (`state: present`) e **idempotência** (rodar de novo não muda nada).

Para rodar você precisa de uma conta AWS e de credenciais próprias. **Nunca coloque chaves no código nem no repositório.** Passe-as por variáveis de ambiente:

```bash
pip install ansible boto3 botocore
ansible-galaxy collection install amazon.aws

export AWS_ACCESS_KEY_ID=...        # suas credenciais, fora do repositório
export AWS_SECRET_ACCESS_KEY=...

# o nome do bucket precisa ser único no mundo todo
ansible-playbook ansible/create_bucket.yml -e bucket_name=meu-bucket-unico-123
ansible-playbook ansible/create_bucket.yml -e bucket_name=meu-bucket-unico-123   # 2ª vez: nada muda (ok)
```

Na primeira execução a tarefa aparece como `changed`; na segunda, como `ok`. Esse playbook não foi executado pelo grupo para este trabalho: ele foi lido e explicado. Lembre que recursos na AWS podem gerar custo; apague o bucket depois do teste.

## Problemas comuns

- **O pipeline não dispara:** confira que o arquivo está em `.github/workflows/` (com esse nome de pasta) e que o push foi na branch `main`. Repositórios antigos podem usar `master`; nesse caso ajuste `branches` no `on`.
- **Fork sem execuções:** habilite os workflows na aba Actions.
- **O YAML não carrega:** a indentação importa. Use espaços, nunca tabulação.
- **Aviso sobre Node.js 20:** o GitHub mostra um aviso sobre o `actions/checkout@v4`. É só um aviso e não faz o pipeline falhar.
