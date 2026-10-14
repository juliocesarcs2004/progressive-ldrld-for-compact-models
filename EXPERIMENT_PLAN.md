# Plano de reprodução - segunda entrega

## Objetivo imediato

Reproduzir o baseline LDRLD no CIFAR-100 com professor ResNet32x4 e aluno
ResNet8x4. A reprodução deve anteceder qualquer alteração para a versão
progressiva proposta.

## Configuração de referência

| Item | Valor |
| --- | --- |
| Dataset | CIFAR-100 |
| Professor | ResNet32x4 |
| Aluno | ResNet8x4 |
| Método | LDRLD com profundidade fixa |
| Profundidade `k` | 7 |
| Temperatura `kd_T` | 4 |
| Peso da classificação `r` | 1.0 |
| Peso relacional local `a` | 10.5 |
| Peso de não-alvo `b` | 7.0 |
| Épocas | 240 |
| Batch size | 64 |
| Otimizador | SGD, momentum 0.9, weight decay 5e-4 |
| Taxa de aprendizado | 0.05, decaimentos nas épocas 150, 180 e 210 |
| Sementes planejadas | 1, 2 e 3 |

## Comando de referência

Após instalar as dependências e baixar o checkpoint do professor:

```bash
.venv/bin/python train_student.py \
  --path_t ./save/models/resnet32x4_vanilla/ckpt_epoch_240.pth \
  --distill ldrld \
  --model_s resnet8x4 \
  -r 1.0 -a 10.5 -b 7.0 --k 7 --kd_T 4 \
  --seed 1 --trial ldrld_fixed_seed1
```

## Estrutura de artefatos

* `data/`: CIFAR-100 baixado localmente.
* `save/models/`: checkpoints pré-treinados do professor.
* `save/student_model/`: checkpoints gerados pelo código-base.
* `artifacts/metrics/`: CSVs por execução e tabelas agregadas.
* `artifacts/figures/`: curvas e gráficos prontos para o relatório.
* `artifacts/checkpoints/`: cópias selecionadas de checkpoints finais.

## Critério de validação do baseline

Para o par ResNet32x4 -> ResNet8x4, o artigo reporta 77.20% de Top-1 para
o LDRLD. O resultado será comparado como média de três sementes, com o
desvio-padrão e a diferença em relação a esse valor explicitamente reportados.
