\# 🚨 Projeto F.R.A.U.D.E  

\## Framework Relacional para Análise Unificada de Detecção Estrutural



Fraude digital raramente aparece como evento isolado.  

Ela emerge como estrutura.



Este projeto demonstra como modelagem em grafo + Graph Data Science revelam padrões coordenados invisíveis à análise estatística tradicional.



---



\## 📌 Problema



Campanhas digitais geram milhões de eventos aparentemente normais.  

Métricas agregadas indicam anomalias, mas não revelam organização estrutural.



---



\## ⚠ Limitações da Análise Estatística



Embora métricas agregadas revelem anomalias — como alta conversão e baixa variabilidade temporal — elas não permitem identificar:



\- Estrutura hierárquica

\- Compartilhamento de dispositivos

\- Comunidades coordenadas

\- Pontos centrais de controle



A estatística detecta comportamento.  

O grafo detecta organização.



---



\## 🏗 Modelagem em Grafo



Entidades:



\- Device

\- Click

\- IP



Relacionamentos:



\- (Device)-\[:MADE]->(Click)

\- (Click)-\[:FROM\_IP]->(IP)



---



\## 🔎 Graph Data Science



Aplicação do algoritmo Louvain:



\- 4 comunidades detectadas

\- Modularity: 0.48

\- Comunidade 4899 com 100% fraude



---



\## 📊 Engenharia de Features



Features estruturais criadas:



\- Tamanho da comunidade

\- Densidade interna

\- Shared IP count

\- Centralidade



---



\## 🤖 Machine Learning



Comparação:



Baseline (features estatísticas)  

vs  

Modelo com features estruturais



Resultado: melhoria significativa na separação de fraude coordenada.



---



\## 🧠 Conclusão



Fraude não é evento.  

Fraude é rede.

\##<! LOTTI>



---
![Cluster Fraudulento](images/campain.png)
![Cluster Fraudulento](images/click.png)
![Cluster Fraudulento](images/device.png)
![Cluster Fraudulento](images/strong link.png)
![Cluster Fraudulento](images/ip.png)
\## 🛠 Tecnologias



\- Python

\- Neo4j

\- Graph Data Science

\- Scikit-learn

\- Pandas

