# e2-rep3 — 2026-11-18 16:34

- Experimento (E0/E1/E2/E3/E4): E2 (garantia com 2 UEs / célula saturada), roteiro LAB-2026-11-18.
- UEs usadas (qual SIM/IMSI, qual fatia, IP) e comando do ue_traffic.py:
  - UE-A 001010000000040 (celular), SST=1, DNN internet, 10.45.0.2
  - UE-B 001010000000001 (Galaxy A33 RXCT400VHKF), SST=2, DNN internet2: 10.46.0.5, depois 10.46.0.6 após o
    restart da ativação (flood SST2 reapontado às 16:32:01)
  - FWA 001010123456789 no SST=1 (10.45.0.3), sem tráfego de teste
  - Sem ue_traffic.py. Carga: udpflood.py no UPF, 4 processos por fatia, 1800 s
- Alvo da intenção / janela: intenção 15, 243 Mbps no SST=1, janela 16:30–16:33
- UPF_SHAPING: false
- Vazão antes / durante / depois (média do probe, ogstun / ogstun2, Mbps):
  - scheduled: SST1 1600 / SST2 1600
  - applied:   SST1 2279 / SST2 2266
  - reverted:  SST1 1475 / SST2 1475
  - Mesma limitação das reps 1 e 2: carga oferecida no tun do UPF (antes do rádio), as duas fatias iguais.
- Restart do gNB: ativação 52.3 s (CN 16.1 s, RAN 52.3 s; restart do gNB 29.1 s). Reversão 31.4 s (restart 20.3 s).
  Status: applied -> reverted (reversão correta).
  UEs: o 0001 caiu no restart da ativação e voltou com dois toggles de modo avião via adb (16:30:40, 16:31:25).
- Algo estranho: igual à rep2 (o 0001 não volta sozinho depois de restart do gNB).
- ue/ tem a pasta do ue_traffic.py desta repetição? n
