# Simulador de Lente Gravitacional

Simulador interativo de lente gravitacional forte, escrito em Python. A imagem observada de uma galáxia de fundo é obtida por *ray tracing* inverso a partir da equação da lente fina, com distâncias de diâmetro angular em cosmologia ΛCDM plana, e é exibida ao lado de um esquema em perspectiva dos raios entre fonte, lente e observador. Dois perfis de massa estão implementados: **massa pontual** e **Esfera Isotérmica Singular (SIS)**.

O trabalho tem finalidade didática e acadêmica. Posição e forma das imagens decorrem exclusivamente da equação da lente; cores, textura e brilho da galáxia lente são apenas ilustrativos.

![Interface do simulador com a fonte alinhada: anel de Einstein (esquerda) e trajetória dos raios (direita)](docs/figuras/modo_azul.png)

## Sumário

- [Modelo físico](#modelo-físico)
- [Método numérico](#método-numérico)
- [Validação](#validação)
- [Resultados](#resultados)
- [Instalação e uso](#instalação-e-uso)
- [Reprodutibilidade](#reprodutibilidade)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Limitações](#limitações)
- [Referências](#referências)

## Modelo físico

### Equação da lente

Na aproximação de lente fina, a posição angular verdadeira da fonte, $\boldsymbol\beta$, e a posição angular observada, $\boldsymbol\theta$, relacionam-se por

$$
\boldsymbol\beta = \boldsymbol\theta - \boldsymbol\alpha(\boldsymbol\theta),
$$

em que $\boldsymbol\alpha$ é o ângulo de deflexão reduzido, determinado pela distribuição de massa da lente.

### Perfis de massa

| Perfil | Parâmetro | Raio de Einstein $\theta_E$ | Deflexão $\boldsymbol\alpha(\boldsymbol\theta)$ |
|---|---|---|---|
| Massa pontual | massa $M$ | $\sqrt{\dfrac{4GM}{c^2}\dfrac{D_{LS}}{D_L D_S}}$ | $\theta_E^2\,\boldsymbol\theta/\lvert\boldsymbol\theta\rvert^2$ |
| SIS | dispersão de velocidades $\sigma_v$ | $4\pi\left(\dfrac{\sigma_v}{c}\right)^2\dfrac{D_{LS}}{D_S}$ | $\theta_E\,\boldsymbol\theta/\lvert\boldsymbol\theta\rvert$ |

$D_L$, $D_S$ e $D_{LS}$ são as distâncias de diâmetro angular observador–lente, observador–fonte e lente–fonte. Como a massa total da SIS diverge, esse perfil é parametrizado por $\sigma_v$.

### Imagens

Para uma fonte pontual a uma distância $\beta = \lvert\boldsymbol\beta\rvert$ do eixo óptico, as imagens ficam sobre a reta que passa pela lente e pela fonte:

- **Massa pontual:** sempre duas imagens, em $\theta_\pm = \tfrac{1}{2}\left(\beta \pm \sqrt{\beta^2 + 4\theta_E^2}\right)$, em lados opostos da lente.
- **SIS:** duas imagens, em $\theta_\pm = \beta \pm \theta_E$ e separadas por $2\theta_E$, se $\beta < \theta_E$; uma única imagem, $\theta_+$, se $\beta \ge \theta_E$.

Nos dois perfis, o alinhamento perfeito ($\beta = 0$) produz um anel de Einstein de raio $\theta_E$.

### Cosmologia

As distâncias são calculadas com `astropy.cosmology.FlatLambdaCDM`, com $H_0 = 67{,}4$ km s⁻¹ Mpc⁻¹ e $\Omega_m = 0{,}315$ (Planck 2018), para $z_L = 0{,}5$ e $z_S = 2{,}0$. Nessas condições, $\theta_E \approx 2{,}00''$ para $M \approx 10^{12}\,M_\odot$ (massa pontual) e $\theta_E \approx 1{,}14''$ para $\sigma_v = 250$ km/s (SIS). O deslocamento transversal do observador, em kpc comóveis, altera a posição angular efetiva da fonte (paralaxe).

## Método numérico

1. **Malha angular.** O plano da imagem é amostrado por uma malha regular de 800 × 800 pixels num campo de visão de 10″ (passo de 0,0125″).
2. ***Ray tracing* inverso.** Para cada pixel $\boldsymbol\theta$, calcula-se $\boldsymbol\beta$ pela equação da lente, de forma vetorizada com NumPy, e amostra-se nesse ponto o perfil de brilho gaussiano circular da fonte. Esse procedimento conserva o brilho superficial, de modo que a amplificação aparece como distorção da área das imagens.
3. **Singularidade central.** Nos dois perfis, $\boldsymbol\alpha$ não tem direção definida em $\boldsymbol\theta = 0$. Em malhas de lado ímpar, o pixel central é excluído (intensidade nula), o que evita um ponto brilhante espúrio no alinhamento; em malhas de lado par, esse pixel não existe.
4. **Composição visual.** A intensidade é colorizada (paleta azul ou paleta *inferno*, em falsa cor) e somada à luz difusa da galáxia lente e a um fundo estelar de semente fixa.
5. **Esquema dos raios.** O painel da direita usa as soluções analíticas $\theta_\pm$ da mesma equação, em coordenadas comóveis. As direções transversais são ampliadas para tornar o desvio visível; os ângulos desenhados não devem ser medidos como deflexões reais.

A interface PyQt6 agrupa os redesenhos num temporizador de 16 ms; qualquer alteração de parâmetro atualiza a imagem e o esquema juntos.

## Validação

### Testes automatizados

A suíte `unittest` (33 testes, executáveis sem servidor gráfico) verifica:

- o raio do anel e as soluções da equação da lente nos dois perfis;
- a proporcionalidade $\theta_E \propto \sigma_v^2$ e a deflexão de módulo constante da SIS;
- o número de imagens dentro e fora de $\theta_E$ (SIS) e a separação $2\theta_E$;
- a geometria e a paralaxe dos raios do esquema;
- o tratamento do pixel central singular em resoluções ímpares e pares;
- os controles da interface, a troca de perfil e de paleta e a escolha do backend Qt.

### Comparação com as soluções analíticas

As grandezas medidas na imagem renderizada (malha de 800 × 800, campo de 10″) foram comparadas com os valores analíticos (`docs/medicoes.py`):

| Grandeza | Faixa testada | Resultado |
|---|---|---|
| $\theta_E$ (massa pontual) | $M = 0{,}5$ a $4 \times 10^{12}\,M_\odot$ | erro relativo < 0,06%; ajuste $\theta_E \propto M^{0{,}4997}$ |
| $\theta_E$ (SIS) | $\sigma_v = 200$ a $350$ km/s | erro relativo ≤ 0,17%; ajuste $\theta_E \propto \sigma_v^{1{,}998}$ |
| $\theta_\pm$ (massa pontual) | $\beta = 0{,}25$ a $3{,}0''$ | desvio < 0,007″ (≈ 0,5 pixel) |
| $\theta_\pm$ (SIS) | $\beta = 0{,}25$ a $2{,}0''$ | desvio < 0,007″, exceto a imagem interna em $\beta = 1{,}5''$ ($\theta_- \approx -0{,}14''$, junto ao centro singular), com 0,027″ |

Os expoentes ajustados reproduzem as leis $\theta_E \propto M^{1/2}$ e $\theta_E \propto \sigma_v^{2}$.

## Resultados

Para comparar os dois perfis com o mesmo raio de Einstein, a figura abaixo usa uma SIS com $\sigma_v = 300$ km/s ($\theta_E = 1{,}64''$) e a massa pontual equivalente ($M \approx 6{,}8 \times 10^{11}\,M_\odot$). O círculo tracejado marca $\theta_E$. Com a fonte em $\beta = 1{,}3\,\theta_E$, a massa pontual ainda forma uma imagem secundária fraca no interior do anel, enquanto a SIS forma apenas uma imagem, como previsto pela teoria.

![Massa pontual (acima) e SIS (abaixo) com o mesmo θ_E, para β = 0,5, 0,9 e 1,3 θ_E](docs/figuras/simulador/comparacao_modelos.png)

As demais figuras estão em `docs/figuras/`:

| Arquivo | Conteúdo |
|---|---|
| `simulador/anel_pontual_modos.png` | Anel de Einstein no estado inicial, nas paletas azul e *inferno* |
| `simulador/anel_pontual_massas.png` | Anel para quatro massas (massa pontual) |
| `simulador/anel_sis_sigma_v.png` | Anel para quatro valores de $\sigma_v$ (SIS) |
| `simulador/desalinhamento_pontual.png` | Massa pontual para quatro posições da fonte |
| `simulador/desalinhamento_sis.png` | SIS para quatro posições da fonte, incluindo $\beta > \theta_E$ |
| `graficos/grafico_massa_raio_einstein.png` | $\theta_E$ medido e analítico em função de $M$ |
| `graficos/grafico_sis_raio_sigma_v.png` | $\theta_E$ medido e analítico em função de $\sigma_v$ |
| `graficos/grafico_posicoes_imagens.png` | $\theta_\pm$ medido e analítico (massa pontual) |
| `graficos/grafico_sis_posicoes_imagens.png` | $\theta_\pm$ medido e analítico (SIS) |
| `graficos/grafico_desempenho_resolucao.png` | Tempo por quadro em função da resolução |

O tempo de processamento por quadro registrado foi de cerca de 80 ms (mediana) para 800 × 800 pixels, com crescimento aproximadamente linear no número de pixels. São observações de um único ambiente (backend *offscreen*, sem isolamento de CPU), não garantias de desempenho.

## Instalação e uso

Requer Python 3 (validado com 3.14) e um ambiente gráfico capaz de executar Qt 6.

```sh
git clone https://github.com/Exsideribus/Simulador-de-Lente-Gravitacional.git
cd Simulador-de-Lente-Gravitacional
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

O `requirements.txt` fixa NumPy, Astropy, SciPy (exigida pelo Astropy), PyQt6 e pyqtgraph, além de Matplotlib, usado apenas na geração das figuras.

A janela abre com o perfil de massa pontual e a fonte alinhada, exibindo o anel de Einstein.

| Grupo | Controle | Faixa |
|---|---|---|
| Fonte | Posição X e Y | ±5,16″ |
| Fonte | Tamanho (σ da gaussiana) | 0,002″ a 0,41″ |
| Lente | Perfil | massa pontual ou SIS |
| Lente | Massa (massa pontual) | 10¹¹ a 5 × 10¹² M☉ |
| Lente | Dispersão $\sigma_v$ (SIS) | 150 a 400 km/s |
| Lente | Alinhar · formar anel | centraliza fonte e observador |
| Observador | Posição X e Y | ±20 kpc comóveis |
| Imagem | Ver em infravermelho / Voltar ao anel azul | alterna a paleta |

O valor atual de $\theta_E$ é exibido na interface. O modo "infravermelho" é apenas uma visualização em falsa cor da mesma intensidade; não há modelo espectral.

<table>
<tr>
<td><img src="docs/figuras/modelo_pontual_fonte_deslocada.png" alt="Massa pontual com a fonte deslocada: dois arcos em lados opostos da lente"></td>
<td><img src="docs/figuras/modelo_sis_duas_imagens.png" alt="SIS com a fonte deslocada: duas imagens a distâncias diferentes da lente"></td>
</tr>
<tr>
<td align="center">Massa pontual, β = −0,83″: dois arcos em lados opostos da lente</td>
<td align="center">SIS (σᵥ = 250 km/s, θ_E = 1,14″), β = −0,83″: imagens em β ± θ_E (+0,31″ e −1,97″)</td>
</tr>
</table>

Em WSL com `DISPLAY` definido, o programa prefere o backend X11 (`xcb`) do Qt; um valor explícito de `QT_QPA_PLATFORM` é sempre respeitado.

## Reprodutibilidade

Todos os comandos são executados a partir da raiz do projeto.

```sh
QT_QPA_PLATFORM=offscreen python -m unittest discover -s tests -v   # testes
python docs/medicoes.py              # medições → docs/medicoes_resultados.json
python docs/coletar_evidencias.py    # versões, parâmetros e tempos → docs/evidencias_tecnicas.json
python docs/gerar_graficos.py        # gráficos → docs/figuras/graficos/
QT_QPA_PLATFORM=offscreen python docs/gerar_figuras_resultados.py   # imagens → docs/figuras/simulador/
```

No PowerShell, defina antes `$env:QT_QPA_PLATFORM="offscreen"`. `gerar_figuras_resultados.py` aceita `--modo inferno` (falsa cor), `--sem-guia` (sem o círculo de $\theta_E$) e `--interface` (captura da janela).

## Estrutura do projeto

```
.
├── main.py                 Ponto de entrada e parâmetros iniciais
├── core/
│   ├── cosmologia.py       Distâncias de diâmetro angular (Astropy)
│   ├── equacoes.py         Raio de Einstein e equação da lente (pontual e SIS)
│   └── geometria.py        Posições analíticas das imagens e raios do esquema
├── render/
│   ├── gerador_fonte.py    Perfil de brilho gaussiano da fonte
│   └── ray_tracing.py      Malha angular, ray tracing inverso e colorização
├── ui/
│   ├── janela.py           Janela principal e controles
│   ├── diagrama.py         Esquema em perspectiva dos raios
│   └── tema.py             Paletas de cores
├── tests/                  Testes automatizados (unittest)
└── docs/
    ├── RELATORIO_TECNICO.md
    ├── medicoes.py, coletar_evidencias.py
    ├── gerar_graficos.py, gerar_figuras_resultados.py
    ├── *.json              Resultados registrados
    └── figuras/            Capturas, gráficos e imagens simuladas
```

O [relatório técnico](docs/RELATORIO_TECNICO.md) detalha símbolos e unidades, a dedução de $\theta_E$, a construção dos raios, a precisão numérica e o desempenho. Ele foi redigido para a versão com lente de massa pontual; o perfil SIS está documentado neste README.

## Limitações

- Lente de plano único, com perfil pontual ou SIS: sem elipticidade, cisalhamento externo, subestrutura ou múltiplos planos.
- Fonte gaussiana circular; o ícone em espiral do esquema é ilustrativo.
- Sem fotometria absoluta, função de espalhamento pontual (PSF), ruído instrumental ou modelo espectral.
- Os controles deslizantes têm passos inteiros, o que quantiza massa, posição e tamanho; o valor efetivo pode diferir ligeiramente do nominal.
- Redshifts, cosmologia, campo de visão e resolução são definidos em `main.py`, não na interface.
- Imagens fora do campo de 10″ não são exibidas; uma tela sem imagens não indica necessariamente falha.

## Referências

- Schneider, P.; Ehlers, J.; Falco, E. E. *Gravitational Lenses*. Berlin: Springer, 1992.
- Narayan, R.; Bartelmann, M. *Lectures on Gravitational Lensing*. arXiv:astro-ph/9606001, 1996.
- Planck Collaboration. Planck 2018 results. VI. Cosmological parameters. *Astronomy & Astrophysics*, 641, A6, 2020.
- Astropy Collaboration. The Astropy Project: Sustaining and Growing a Community-oriented Open-source Project. *The Astrophysical Journal*, 935, 167, 2022.

## Licença

Distribuído sob a licença MIT; consulte [LICENSE](LICENSE). Copyright © 2026 Matheus Najal Cruz.
