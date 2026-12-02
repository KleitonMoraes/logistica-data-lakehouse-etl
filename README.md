[01_gerador_dados.py](https://github.com/user-attachments/files/35745722/01_gerador_dados.py)
"""
01_gerador_dados.py
Projeto: Logistica Data Lakehouse ETL (Arquitetura Medalhao)
Descricao: Gera bases simuladas de WMS, TMS e SAC na camada Bronze com sujeiras reais.
"""

import os
import random
from datetime import datetime, timedelta
import numpy as np
import pandas as pd

# Configuracao de semente para reprodutibilidade
random.seed(42)
np.random.seed(42)

# Criar diretorios da Arquitetura Medalhao
os.makedirs("data/01_bronze_raw", exist_ok=True)
os.makedirs("data/02_silver_trusted", exist_ok=True)
os.makedirs("data/03_gold_analytics", exist_ok=True)

NUM_PEDIDOS = 5000
CDS = ["CD Curitiba", "CD Sao Paulo", "CD Joinville", "CD Campinas"]
TRANSPORTADORAS = ["Expresso Sul", "TransBrasil", "Rapido Sul", "LogMaster"]

wms_records = []
tms_records = []
sac_records = []

data_base = datetime(2026, 10, 1)
sac_id = 1

for i in range(1, NUM_PEDIDOS + 1):
    id_limpo = f"PED-{i:04d}"
    cd = random.choice(CDS)
    peso_kg = round(random.uniform(1.5, 85.0), 2)
    cubagem_m3 = round(peso_kg * random.uniform(0.003, 0.008), 3)
    data_sep = data_base + timedelta(days=random.randint(0, 45))

    # 1. WMS (Expedicao)
    wms_records.append({
        "id_pedido": id_limpo,
        "centro_distribuicao": cd,
        "peso_kg": peso_kg,
        "cubagem_m3": cubagem_m3,
        "data_separacao": data_sep.strftime("%Y-%m-%d")
    })

    # 2. TMS (Transporte) - Simulando sujeira de integracao em ~15% dos IDs
    id_sujo = id_limpo
    r_sujeira = random.random()
    if r_sujeira < 0.06:
        id_sujo = f"  {id_limpo.lower()} "
    elif r_sujeira < 0.11:
        id_sujo = id_limpo.replace("-", "_")
    elif r_sujeira < 0.16:
        id_sujo = f"BR-{id_limpo.lower()}"

    transp = random.choice(TRANSPORTADORAS)
    data_coleta = data_sep + timedelta(days=1 if random.random() < 0.8 else 2)
    prazo_dias = random.randint(2, 6)
    data_previsao = data_coleta + timedelta(days=prazo_dias)

    atraso = random.randint(1, 4) if random.random() < 0.18 else (0 if random.random() < 0.7 else -1)
    data_entrega = data_previsao + timedelta(days=atraso)

    # ~8% de valores nulos no frete
    valor_frete = np.nan if random.random() < 0.08 else round(18 + peso_kg * random.uniform(1.1, 2.4), 2)

    tms_records.append({
        "id_pedido": id_sujo,
        "transportadora": transp,
        "data_coleta": data_coleta.strftime("%Y-%m-%d"),
        "data_previsao": data_previsao.strftime("%Y-%m-%d"),
        "data_entrega_real": data_entrega.strftime("%Y-%m-%d"),
        "valor_frete": valor_frete
    })

    # 3. SAC (Ocorrencias em ~18% dos pedidos)
    if random.random() < 0.18:
        tipo_occ = random.choices(
            ["Atraso", "Avaria", "Extravio", "Sem Ocorrencia"],
            weights=[0.45, 0.30, 0.15, 0.10]
        )[0]
        sac_records.append({
            "id_ocorrencia": f"SAC-{sac_id:04d}",
            "id_pedido": f" {id_limpo.lower()} " if random.random() < 0.2 else id_limpo,
            "tipo_ocorrencia": tipo_occ,
            "status_chamado": "Resolvido" if random.random() < 0.7 else "Em Tratativa"
        })
        sac_id += 1

# Exportando arquivos na Camada Bronze
pd.DataFrame(wms_records).to_csv("data/01_bronze_raw/wms_expedicao.csv", index=False)
pd.DataFrame(tms_records).to_json("data/01_bronze_raw/tms_transporte.json", orient="records", indent=2)
pd.DataFrame(sac_records).to_excel("data/01_bronze_raw/sac_ocorrencias.xlsx", index=False)

print("Camada Bronze gerada com sucesso na pasta data/01_bronze_raw/!")
