# Exemplos de CI usados no trabalho

Estes arquivos são **só para consulta**: estão fora de `.github/workflows/`, então o GitHub **não** os executa. Para testar um deles, copie o conteúdo para `.github/workflows/ci.yml` do seu repositório e faça commit na `main`.

| Arquivo | O que mostra | Resultado no Actions | Commit no repositório |
|---|---|---|---|
| [`01-sucesso.yml`](01-sucesso.yml) | Pipeline do enunciado, tudo certo | verde | `ci: adiciona pipeline basico do Trabalho 2` |
| [`02-falha-exit1.yml`](02-falha-exit1.yml) | Passo "Rodar testes" quebrado de propósito com `exit 1` | vermelho | `test: quebra o pipeline de proposito (exit 1)` |
| [`03-restaurado.yml`](03-restaurado.yml) | Passo devolvido ao normal | verde de novo | `fix: restaura o passo Rodar testes` |

## A única diferença entre sucesso e falha

```diff
       - name: Rodar testes
-        run: echo "Testes concluidos com sucesso!"
+        run: exit 1
```

## Por que `exit 1` derruba o pipeline

Todo comando termina com um **código de saída**. `0` significa sucesso e qualquer outro número significa erro. O GitHub Actions olha esse código em cada passo: se não for `0`, marca o passo como falho, **não executa os passos seguintes** e deixa o pipeline vermelho. Aqui, `exit 1` força esse erro de propósito, sem precisar de um teste de verdade.

Num projeto real, o passo "Rodar testes" chamaria um comando de testes (como `pytest` ou `npm test`) que termina com código diferente de `0` quando algum teste falha. O efeito é o mesmo: a versão com defeito não avança.

## O que observar nas execuções

- **Verde:** os três passos (checkout, verificar estrutura, rodar testes) com visto verde.
- **Vermelho:** o passo "Rodar testes" marcado com X, e o pipeline parado ali.
- **De volta ao verde:** nada mais precisou mudar além do passo restaurado.
