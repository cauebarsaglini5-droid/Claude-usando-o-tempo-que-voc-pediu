# Claude-usando-o-tempo-que-voc-pediu
Com esse projeto o claude irá usar o tempo que você pediu mesmo usando uma das versões mais baixas dele que é o Claude Sonnet 5.6 médio que é o que funciona com esse projeto, por exemplo se você pedir para ele se dedicar 6 horas para fazer um jogo ele irá utilizar essas 6 horas e isso bom, porque ele até vai pesquisar como melhorar o seu jogo.

{
  "project_name": "Open World Marathon Game",
  "duration_minutes": 360,
  "target_fps": 60,
  "checkpoint_interval_minutes": 30,
  "web_research_enabled": true,
  "priorities": [
    "jogabilidade e loop principal jogavel desde cedo",
    "melhoria visual e de iluminacao/materiais",
    "otimizacao de desempenho (LOD, culling, batching, memoria)"
  ]
}

open-world-marathon-runner/
├── README.md                  # Como rodar o projeto e configurar o tempo (ex.: 6h)
├── CLAUDE.md                  # Regras principais, foco em gráficos + FPS e ritmo de trabalho
├── config/
│   └── run_config.json        # Duração em minutos (ex.: 360), alvo de FPS e temas de pesquisa
├── scripts/
│   ├── timer_status.py        # Calcula tempo decorrido, restante e fase atual da execução
│   └── check_build_and_fps.sh # Roda testes/build e mede métricas básicas antes de avançar
├── docs/
│   ├── PLAN.md                # Escopo do jogo de mundo aberto dividido em marcos (milestones)
│   ├── RESEARCH_LOG.md        # O que foi pesquisado na web, o que funcionou e o que foi descartado
│   └── PROGRESS.md            # Resumo de cada ciclo (o que mudou, FPS antes/depois, próximos passos)
└── game/                      # Código e ativos do jogo

import json
import sys
from datetime import datetime, timezone
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
CONFIG_PATH = ROOT / "config" / "run_config.json"
STATE_PATH = ROOT / "docs" / ".session_start.txt"

def main():
    config = json.loads(CONFIG_PATH.read_text(encoding="utf-8"))
    total_minutes = float(config.get("duration_minutes", 360))

    if "--reset" in sys.argv or not STATE_PATH.exists():
        now = datetime.now(timezone.utc)
        STATE_PATH.write_text(now.isoformat(), encoding="utf-8")
        print(f"Sessao iniciada em (UTC): {now.isoformat()}")
        print(f"Duracao total: {total_minutes:.0f} min ({total_minutes/60:.1f} h)")
        return

    start = datetime.fromisoformat(STATE_PATH.read_text(encoding="utf-8").strip())
    now = datetime.now(timezone.utc)
    elapsed_min = (now - start).total_seconds() / 60.0
    remaining_min = max(0.0, total_minutes - elapsed_min)

    if remaining_min <= 15:
        phase = "FINALIZACAO (polimento, correcao de bugs, estabilizacao e empacotamento)"
    elif elapsed_min < total_minutes * 0.25:
        phase = "FASE 1 - FUNDACAO (prototipo jogavel, mundo base, camera e movimento)"
    elif elapsed_min < total_minutes * 0.70:
        phase = "FASE 2 - EXPANSAO E PESQUISA (conteudo, visuais + pesquisa web + otimizacao)"
    else:
        phase = "FASE 3 - REFINAMENTO (equilibrio entre graficos e FPS, testes de carga)"

    print(f"Decorrido: {elapsed_min:.1f} min | Restante: {remaining_min:.1f} min")
    print(f"Fase atual: {phase}")

if __name__ == "__main__":
    main()

# Diretrizes de Execucao Continua

Voce esta construindo este projeto dentro de uma janela de tempo definida em `config/run_config.json` (ex.: 6 horas).

## Regra principal de tempo
- Antes de comecar um novo ciclo ou decidir parar, execute `python scripts/timer_status.py`.
- Enquanto houver tempo restante significativo (por exemplo, mais de 10 minutos), **nao declare o trabalho concluido** apenas porque uma versao inicial funciona. Continue iterando com melhorias concretas.
- Salve alteracoes em etapas coerentes e atualize `docs/PROGRESS.md` a cada ciclo.

## Pesquisa na web para graficos + desempenho
- Quando precisar melhorar visuais (iluminacao, sombras, vegetacao, agua, pos-processamento, shaders, texturas), pesquise na internet tecnicas e padroes adequados ao motor/linguagem escolhido.
- Para cada melhoria visual aplicada, registre em `docs/RESEARCH_LOG.md`:
  1. O que foi pesquisado e qual tecnica foi escolhida.
  2. Como evitar queda brusca de FPS (ex.: *frustum culling*, *LOD*, *instancing*, reduzir *draw calls*, texturas comprimidas, evitar alocacoes por frame).
  3. Se a mudanca manteve a fluidez ou se precisou ser ajustada/revertida.

## Equilibrio entre graficos e desempenho
- Nunca sacrifique a jogabilidade ou o FPS alvo por efeitos pesados sem controle.
- Prefira ganhos visuais de alto impacto e baixo custo antes de efeitos caros.
- Ao final do tempo disponivel, garanta que o jogo abra sem erros criticos e tenha um resumo claro do que foi criado.


