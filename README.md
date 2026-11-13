# Simulador de Lente Gravitacional

Aplicação desktop interativa, escrita em Python, que simula a lente gravitacional forte: o desvio da luz de uma galáxia distante pelo campo gravitacional de uma galáxia massiva situada entre ela e o observador. A imagem que o telescópio receberia é calculada por ray tracing inverso a partir da equação da lente e exibida ao lado de um esquema em perspectiva com os raios de luz entre a fonte, a lente e o observador.

O projeto tem finalidade didática e acadêmica. A posição e a forma das imagens vêm da equação da lente em cosmologia ΛCDM plana; cores, textura e brilho da galáxia central são apenas ilustrativos e estão identificados como tal na documentação.

![Interface do simulador com a fonte alinhada: anel de Einstein à esquerda e trajetória dos raios à direita](docs/figuras/modo_azul.png)

## Sumário

- [Funcionalidades](#funcionalidades)
- [Fundamentação física](#fundamentação-física)
- [Instalação](#instalação)
- [Uso](#uso)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Arquitetura e fluxo de cálculo](#arquitetura-e-fluxo-de-cálculo)
- [Testes](#testes)
- [Medições e gráficos](#medições-e-gráficos)
- [Limitações](#limitações)
- [Documentação técnica](#documentação-técnica)
- [Licença](#licença)

## Funcionalidades

- Dois modelos de distribuição de massa para a lente, selecionáveis na interface: **massa pontual** e **Esfera Isotérmica Singular (SIS)**.
- Imagem do telescópio por ray tracing inverso vetorizado com NumPy, em malha de 800 x 800 pixels e campo de visão de 10 arcsec.
- Esquema em perspectiva da fonte, da lente, dos raios e do observador, construído com as soluções analíticas da mesma equação usada na imagem. A imagem e os raios são atualizados juntos.
- Controles de posição e tamanho da fonte, de massa (massa pontual) ou dispersão de velocidades σᵥ (SIS) e de posição transversal do observador, com paralaxe.
- Alternância entre a paleta azul e a visualização de intensidade em falsa cor (paleta inferno), sem alterar parâmetros físicos nem o campo de visão.
- Botão de alinhamento que centraliza fonte e observador para formar o anel de Einstein, preservando modelo, massa ou σᵥ e paleta.
- Distâncias cosmológicas calculadas com Astropy a partir dos redshifts da lente e da fonte.
- Suíte com 30 testes automatizados e scripts reprodutíveis de medição, coleta de evidências e geração de gráficos.

## Fundamentação física

### Equação da lente

Para uma lente fina, a posição angular verdadeira da fonte β e a posição angular observada θ relacionam-se por

```
β = θ − α(θ)
```

em que α é o ângulo de deflexão reduzido. Para cada pixel θ do plano do observador, o simulador calcula o β correspondente (ray tracing inverso) e amostra a luminosidade da fonte nesse ponto.

### Modelos de lente

| Modelo | Parâmetro de controle | Raio de Einstein | Deflexão reduzida |
|---|---|---|---|
| Massa pontual | massa M (10¹¹ a 5 x 10¹² M☉) | θ_E = √(4GM/c² · D_LS / (D_L D_S)) | α = θ_E² θ / \|θ\|² |
| Esfera Isotérmica Singular (SIS) | dispersão de velocidades σᵥ (150 a 400 km/s) | θ_E = 4π (σᵥ/c)² · D_LS / D_S | α = θ_E θ / \|θ\| |

D_L, D_S e D_LS são as distâncias de diâmetro angular até a lente, até a fonte e entre a lente e a fonte. A massa total da SIS diverge, por isso esse modelo é controlado por σᵥ e não pela massa.

### Posição das imagens

- **Massa pontual:** para β ≠ 0 há duas imagens, em θ = (β ± √(β² + 4θ_E²)) / 2, uma de cada lado da lente. Com β = 0 forma-se um anel de raio θ_E.
- **SIS:** se |β| < θ_E há duas imagens, em θ₊ = β + θ_E e θ₋ = β − θ_E, separadas por 2θ_E; se |β| ≥ θ_E há apenas uma imagem, θ₊; com β = 0 forma-se um anel de raio θ_E.

### Cosmologia

As distâncias vêm de `astropy.cosmology.FlatLambdaCDM` com H₀ = 67,4 km/s/Mpc e Ω_m = 0,315 (Planck 2018). Os valores iniciais são z_lente = 0,5 e z_fonte = 2,0, o que resulta em θ_E ≈ 2,00 arcsec para a massa pontual inicial (cerca de 10¹² M☉) e θ_E ≈ 1,14 arcsec para a SIS com σᵥ = 250 km/s. O observador se desloca em kpc comóveis; sua paralaxe altera a posição angular efetiva da fonte.

## Instalação

### Requisitos

- Python recente. O projeto foi desenvolvido e validado com Python 3.14 e as versões fixadas em `requirements.txt`.
- Ambiente gráfico capaz de executar aplicações Qt 6 (Linux, Windows ou macOS).

### Passos

```sh
git clone https://github.com/Exsideribus/Simulador-de-Lente-Gravitacional.git
cd Simulador-de-Lente-Gravitacional

python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

O `requirements.txt` fixa NumPy, Astropy, PyQt6 e pyqtgraph, que são necessários para executar o simulador, e Matplotlib, usado apenas na geração dos gráficos.

## Uso

```sh
python main.py
```

A janela abre maximizada, com fonte e observador alinhados e o modelo de massa pontual selecionado, o que produz o anel de Einstein.

### Controles

| Grupo | Controle | Faixa |
|---|---|---|
| Fonte | Posição X e Y | ±5,16 arcsec |
| Fonte | Tamanho (σ) | 0,002 a 0,41 arcsec |
| Lente | Modelo | Massa pontual ou SIS |
| Lente | Massa (somente massa pontual) | 10¹¹ a 5 x 10¹² M☉ |
| Lente | Dispersão σᵥ (somente SIS) | 150 a 400 km/s |
| Lente | Alinhar · formar anel | Centraliza fonte e observador |
| Observador | Posição X e Y | ±20 kpc comóveis |
| Imagem | Ver em infravermelho / Voltar ao anel azul | Alterna a paleta |

O raio de Einstein correspondente aos parâmetros atuais aparece na própria interface e é atualizado a cada alteração. Ao trocar o modelo, a interface exibe o controle de massa ou o de σᵥ, conforme o caso.

### Exemplos

Fonte deslocada em cerca de −0,83 arcsec, nos dois modelos. Na massa pontual, a fonte produz duas imagens em arco, uma de cada lado da lente; na SIS, as duas imagens ficam em lados opostos, mas com distâncias à lente diferentes (θ₊ = β + θ_E e θ₋ = β − θ_E).

![Massa pontual com a fonte deslocada: dois arcos em lados opostos da lente](docs/figuras/modelo_pontual_fonte_deslocada.png)

![SIS com a fonte deslocada: duas imagens a distâncias diferentes da lente](docs/figuras/modelo_sis_duas_imagens.png)

### Modo de falsa cor

![Mesma configuração física na paleta inferno](docs/figuras/modo_inferno.png)

O nome "infravermelho" designa apenas o modo de falsa cor: a intensidade calculada é mapeada na paleta inferno. Não há modelo espectral de infravermelho.

### Execução no WSL

Em WSL com a variável `DISPLAY` definida, a inicialização prefere o backend X11 (`xcb`) do Qt. Uma escolha explícita de `QT_QPA_PLATFORM` é sempre preservada. Essa configuração não corrige falhas do serviço de exibição WSLg.

## Estrutura do projeto

```
.
├── main.py                     Ponto de entrada e parâmetros iniciais
├── core/
│   ├── cosmologia.py           Distâncias de diâmetro angular (Astropy)
│   ├── equacoes.py             Raio de Einstein e equação da lente (pontual e SIS)
│   └── geometria.py            Posição das imagens e raios do esquema
├── render/
│   ├── gerador_fonte.py        Perfil de luminosidade gaussiano da fonte
│   └── ray_tracing.py          Malha angular, ray tracing inverso e colorização
├── ui/
│   ├── janela.py               Janela principal, controles e atualização
│   ├── diagrama.py             Esquema em perspectiva dos raios
│   └── tema.py                 Paletas de cores
├── tests/                      Testes automatizados (unittest)
├── docs/
│   ├── RELATORIO_TECNICO.md    Relatório técnico detalhado
│   ├── medicoes.py             Medições do raio de Einstein e das imagens
│   ├── coletar_evidencias.py   Versões, parâmetros efetivos e tempos
│   ├── gerar_graficos.py       Geração dos gráficos dos resultados
│   ├── *.json                  Resultados das medições e evidências coletadas
│   └── figuras/                Capturas da interface e gráficos
├── requirements.txt
└── LICENSE
```

## Arquitetura e fluxo de cálculo

O código é dividido em três camadas.

1. **Núcleo físico (`core`).** `SimuladorLente` guarda o modelo, a massa ou σᵥ e os redshifts, mantém as distâncias cosmológicas e recalcula θ_E sempre que um parâmetro muda. O método `equacao_lente_inversa` aplica a equação da lente a uma malha 2D inteira de forma vetorizada, tratando a singularidade central. O módulo `geometria` resolve analiticamente as posições das imagens (`imagens_pontuais`, `imagens_sis`) e monta os raios (fonte, ponto de impacto na lente, observador) em coordenadas comóveis.
2. **Renderização (`render`).** `MotorRenderizacao` cria a malha angular, deforma-a até o plano da fonte e amostra a gaussiana da fonte (`gerador_fonte`). Em seguida colore o resultado e acrescenta a luz da galáxia lente e um fundo estelar de semente fixa, de modo que mover os controles não faz o céu cintilar.
3. **Interface (`ui`).** A janela PyQt6 conecta os controles ao simulador, ao motor e ao diagrama. Os redesenhos são agrupados por um temporizador de 16 ms, e qualquer controle atualiza imagem e raios juntos.

Fluxo de uma atualização: controle alterado, atualização dos parâmetros do simulador, cálculo da geometria dos raios, ray tracing inverso, colorização e pintura dos dois painéis.

O esquema da direita amplia as direções transversais para tornar o desvio visível e ajusta essa ampliação para manter os raios dentro do painel. Os ângulos desenhados não devem ser medidos como deflexão astronômica.

## Testes

```sh
QT_QPA_PLATFORM=offscreen python -m unittest discover -s tests -v
```

No Windows (PowerShell), defina a variável antes: `$env:QT_QPA_PLATFORM="offscreen"`.

A suíte tem 30 testes e executa sem servidor gráfico:

- `tests/test_visualizacoes.py` e `tests/test_plataforma.py` (13 testes): raio do anel, soluções da equação da lente, conexões dos raios, paralaxe, controles, alternância de paleta e seleção do backend Qt.
- `tests/test_sis.py` (17 testes): raio de Einstein da SIS e sua proporcionalidade com σᵥ², deflexão de módulo constante, duas imagens dentro do raio de Einstein separadas por 2θ_E, imagem única fora dele, anel no alinhamento, raios do esquema e seletor de modelo na interface.

## Medições e gráficos

Os scripts em `docs/` reproduzem os resultados quantitativos. Execute-os a partir da raiz do projeto:

```sh
python docs/medicoes.py            # raio de Einstein e posições das imagens (pontual e SIS)
python docs/coletar_evidencias.py  # versões, parâmetros efetivos e tempos de processamento
python docs/gerar_graficos.py      # gráficos em docs/figuras/graficos/
```

`docs/medicoes.py` usa a malha de 800 x 800 pixels e campo de visão de 10 arcsec, e grava os números em `docs/medicoes_resultados.json`. Nas medições registradas, o raio do anel medido na imagem renderizada difere do valor analítico em no máximo 0,17% (quatro massas no modelo pontual e quatro valores de σᵥ na SIS), e as posições das imagens medidas concordam com as soluções analíticas dentro do passo de pixel da malha (cerca de 0,0125 arcsec).

| Gráfico | Conteúdo |
|---|---|
| `grafico_massa_raio_einstein.png` | Raio de Einstein em função da massa (massa pontual) |
| `grafico_posicoes_imagens.png` | Posições das imagens (massa pontual) |
| `grafico_sis_raio_sigma_v.png` | Raio de Einstein em função de σᵥ (SIS) |
| `grafico_sis_posicoes_imagens.png` | Posições das imagens (SIS) |
| `grafico_desempenho_resolucao.png` | Tempo de processamento por resolução |

Os gráficos ficam em `docs/figuras/graficos/`. Os tempos de processamento são observações datadas, obtidas com o backend offscreen e sem isolamento de CPU; não representam garantia de desempenho em outros ambientes.

## Limitações

- A lente é um único plano com distribuição de massa pontual ou SIS, sem elipticidade, cisalhamento externo ou múltiplos planos.
- A fonte é uma gaussiana circular; o ícone em espiral do esquema é apenas ilustrativo.
- Não há modelagem de amplificação fotométrica absoluta, instrumentação, ruído ou espectro. Cores, textura e luminosidade da galáxia central são decorativas.
- Os controles deslizantes usam valores inteiros, o que quantiza massa, posição e tamanho; o valor efetivo pode diferir ligeiramente do nominal.
- Redshifts, cosmologia, campo de visão e resolução são parâmetros de código (`main.py`), não controles da janela.
- Uma tela escura nem sempre indica falha: a imagem pode estar fora do campo de visão amostrado.

## Documentação técnica

O arquivo [docs/RELATORIO_TECNICO.md](docs/RELATORIO_TECNICO.md) descreve a implementação em detalhe: símbolos e unidades, cosmologia, dedução do raio de Einstein, construção dos raios, formação da aparência visual, comportamento da interface, precisão numérica, desempenho e reprodutibilidade. Ele foi redigido para a versão com lente de massa pontual; o modelo SIS, seus testes e os scripts de medição estão descritos neste README.

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).

Copyright (c) 2026 Matheus Najal Cruz
