# e2-rep1 — 2026-11-18 16:18

- Experimento (E0/E1/E2/E3/E4): E2 (garantia com 2 UEs / célula saturada), roteiro LAB-2026-11-18.
- UEs usadas (qual SIM/IMSI, qual fatia, IP) e comando do ue_traffic.py:
  - UE-A 001010000000040 (celular), SST=1 / SD 111111, DNN internet, 10.45.0.2
  - UE-B 001010000000001 (celular Galaxy A33, serial RXCT400VHKF), SST=2 / SD 222222, DNN **internet2**, 10.46.0.2
    (o 0052 do roteiro não estava ligado; o 0001 foi cadastrado no Mongo do MINAS só para este teste)
  - FWA 001010123456789 também conectada no SST=1 (10.45.0.3), sem tráfego de teste
  - Sem ue_traffic.py. Carga: udpflood.py dentro do UPF, 4 processos por fatia, 1800 s (fwa-flood-sst1 -> 10.45.0.2, fwa-flood-sst2 -> 10.46.0.2)
  - Neste lab o DNN da SST=2 foi renomeado de slice2 para internet2 (smf.yaml, upf.lab.yaml, provision.lab.js)
- Alvo da intenção / janela: intenção 13, 243 Mbps no SST=1, janela 16:14–16:17
- UPF_SHAPING: false
- Vazão antes / durante / depois (média do probe, ogstun / ogstun2, Mbps):
  - scheduled: SST1 1634 / SST2 1634
  - applied:   SST1 1613 / SST2 1613
  - reverted:  SST1 1850 / SST2 1850
  - Os dois SSTs ficam iguais em todas as fases. O probe mede tx_bytes do tun no UPF, ou seja, a carga oferecida
    pelos floods antes do rádio; com UPF_SHAPING=false esse número não reflete o PRB do gNB. Limitação de medição,
    não falha do enforcement.
- Restart do gNB: ativação 47.1 s (CN 5.2 s, RAN 47.1 s; restart do gNB 35.1 s, ratios SST1 min 34 % / max 100 %).
  Reversão 43.2 s (restart 37.3 s, volta a 0/100 nas duas fatias). Status final: applied -> reverted (reversão correta).
  UEs: FWA voltou sozinha; o celular 0001 ficou OUT_OF_SERVICE após o restart da reversão e só voltou com
  modo avião (adb) às 16:19, com IP novo 10.46.0.3.
- Algo estranho: um UE entra e sai a cada ~25 s no AMF (Number of gNB-UEs 2<->3), provavelmente pedido de IMS
  recusado ("DNN Not Supported"). Picos de ~2800 Mbps no probe são artefato da janela do rate().
- ue/ tem a pasta do ue_traffic.py desta repetição? n
