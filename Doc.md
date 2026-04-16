# Revisão de Literatura e Proposição de Problemas em Aprendizado de Máquina com Apoio de IA
## Discente 
- Manoele Braga Colares da Costa

## Objetivo
Investigar um problema real que possa ser tratado com técnicas de aprendizado de máquina (classificação, regressão, agrupamento ou associação), por meio de revisão da literatura científica experimental.


## Revisão da literatura com SciSpace

**Questões de pesquisa geradas**  
- What are the common telehealth problems solved using machine learning techniques like classification, regression, and clustering?
- What are the main application areas and challenges of machine learning in telehealth?
- How is machine learning used to solve specific problems in telemedicine and remote patient monitoring?
- What are the common telehealth problems solved using machine learning techniques like classification, regression, and clustering?
- What are the main application areas and challenges of machine learning in telehealth?
- How is machine learning used to solve specific problems in telemedicine and remote patient monitoring?

**Strings de busca utilizadas** 
- "telehealth" AND ("machine learning" OR "classification" OR "regression" OR "clustering") AND "problems"
- "telemedicine" AND "machine learning" AND ("challenges" OR "applications")
- "digital health" AND "machine learning" AND "problem description"
- telehealth+AND+machine+learning+AND+(classification+OR+regression+OR+clustering)
- telemedicine+AND+machine+learning+AND+challenges
- "remote health monitoring"+AND+machine+learning
- "telemedicine"[Title/Abstract] AND "machine learning"[Title/Abstract] AND ("classification"[Title/Abstract] OR "regression"[Title/Abstract] OR "clustering"[Title/Abstract])
- "telehealth"[Title/Abstract] AND "machine learning"[Title/Abstract] AND "challenges"[Title/Abstract]
- "remote patient monitoring"[Title/Abstract] AND "machine learning"[Title/Abstract]

**Lista dos 8 artigos escolhidos**  
1. Prediction of Respiratory Decompensation in Patients Receiving Home Mechanical Ventilation  
2. Use of Machine Learning to Predict the Glycemic Status of Patients with Diabetes  
3. Respiratory Distress Detection from Telephone Speech Using Acoustic and Prosodic Features  
4. Enhancing efficiency and capacity of telehealth services with intelligent triage  
5. ACRNet: Attention Cube Regression Network for 3D Human Pose Estimation  
6. Automatic diagnosis of the 12-lead ECG using a deep neural network  
7. Real-Time Neonatal Heart and Lung Sound Quality Assessment  
8. Real-Time Health Monitoring Using 5G Networks  

**Texto de revisão da literatura gerado pela ferramenta** 

**TL;DR**

O aprendizado de máquina em telessaúde resolve predição de deterioração clínica, triagem/priorização, monitoramento remoto e problemas operacionais e de infraestrutura. Desafios recorrentes são qualidade e heterogeneidade dos dados, privacidade e limitações de recursos e interpretabilidade.

**Previsão de deterioração clínica**

Previsão precoce de agravamento foi um alvo frequente, especialmente em pacientes monitorados à distância, para reduzir visitas de emergência e internações. Os estudos aplicam modelos preditivos a sinais de ventilação, glicemia e sinais vitais contínuos.

- Problema Predição de descompensação respiratória em pacientes com ventilação mecânica domiciliar que pode levar a emergências e hospitalizações
- Área Monitoramento remoto domiciliar
- Tarefa Predição; tipo não especificado no resumo do estudo
- Desafios dados clínicos subobservados e detecção em tempo real de sinais precoces são apontados como limitações para evitar hospitalizações 

---

## Análise dos artigos com NotebookLM

Carregar os artigos no **NotebookLM** para análise assistida.

**Resumo estruturado da literatura** 

1. Resumo Estruturado: Aprendizado de Máquina na Telemedicina
A literatura examinada demonstra uma transição significativa no processamento de dados médicos, movendo-se de métodos estatísticos clássicos para modelos complexos de aprendizado profundo (Deep Learning).
- Técnicas de Aprendizado de Máquina: As redes neurais profundas predominam, especialmente as Redes Neurais Convolucionais (CNNs) para sinais e imagens
, e as redes LSTM (Long Short-Term Memory) para dados temporais e texto
. Modelos clássicos como Random Forest (RF) e Support Vector Machines (SVM) ainda são amplamente utilizados em cenários com conjuntos de dados menores ou quando a interpretabilidade é prioritária
.
- Atributos (Features): Os atributos variam conforme o domínio:
   - Sinais biológicos: Sinais brutos de ECG ou características acústicas extraídas (loudness, MFCC, jitter, shimmer)
   - Dados de dispositivos: Padrões de uso, conformidade e vazamento em ventiladores mecânicos
   - Texto clínico: Queixas principais de pacientes processadas via embeddings
   - Imagens: Mapas de profundidade e coordenadas 3D de articulações para estimativa de pose

- Principais Desafios: A escassez de bancos de dados digitais anotados sistematicamente é um obstáculo crítico
. O ruído ambiental e a interferência nos sinais capturados em ambientes não controlados (como casas de pacientes) afetam a precisão
. Além disso, a necessidade de baixa latência para aplicações em tempo real e a proteção da privacidade dos dados de saúde são desafios constantes
.
- Técnicas de Pré-processamento: As técnicas comuns incluem normalização (min-max ou z-score)
, filtragem de ruído (passa-banda ou passa-baixa)
, segmentação de sinais e o uso de janelamento temporal para capturar tendências
. No processamento de texto, destacam-se a remoção de stop words e a criação de embeddings de caracteres
.
- Métricas de Avaliação: As métricas mais citadas são F1-Score (pela sua robustez em classes desbalanceadas)
, Acurácia, Sensibilidade (Recall), Especificidade
 e erros estatísticos como MSE (Erro Quadrático Médio) e MAE (Erro Absoluto Médio) para tarefas de regressão

**Tabela comparativa dos artigos analisados**
