# e2-rep2 — 2026-11-18 16:26

- Experimento (E0/E1/E2/E3/E4): E2 (garantia com 2 UEs / célula saturada), roteiro LAB-2026-11-18.
- UEs usadas (qual SIM/IMSI, qual fatia, IP) e comando do ue_traffic.py:
  - UE-A 001010000000040 (celular), SST=1, DNN internet, 10.45.0.2
  - UE-B 001010000000001 (Galaxy A33 RXCT400VHKF), SST=2, DNN internet2: 10.46.0.3, depois 10.46.0.4 após o
    restart da ativação (o flood SST2 foi reapontado automaticamente para o IP novo às 16:23:21)
  - FWA 001010123456789 no SST=1 (10.45.0.3), sem tráfego de teste
  - Sem ue_traffic.py. Carga: udpflood.py no UPF, 4 processos por fatia, 1800 s
- Alvo da intenção / janela: intenção 14, 243 Mbps no SST=1, janela 16:22–16:25
- UPF_SHAPING: false
- Vazão antes / durante / depois (média do probe, ogstun / ogstun2, Mbps):
  - scheduled: SST1 1168 / SST2 1168
  - applied:   SST1 1876 / SST2 1866
  - reverted:  SST1 3018 / SST2 3018
  - Mesma limitação da rep1: o probe mede a carga oferecida no tun do UPF (antes do rádio), então as duas fatias
    ficam iguais. As médias variam entre fases por artefato do rate() (picos de ~2800–3000 Mbps), não por efeito do PRB.
- Restart do gNB: ativação 64.5 s (CN 14.8 s, RAN 64.5 s; restart do gNB 30.1 s). Reversão 44.1 s (restart 36.3 s).
  Status: applied -> reverted (reversão correta).
  UEs: o 0001 caiu (OUT_OF_SERVICE) nos dois restarts e voltou com modo avião via adb (16:22:44 e 16:25:27/16:26:13).
- Algo estranho: o 0001 não volta sozinho depois de restart do gNB (o 0040 e a FWA voltam). Ativação mais lenta
  que na rep1 (CN 14.8 s vs 5.2 s).
- ue/ tem a pasta do ue_traffic.py desta repetição? n
