# 🎙️ Roteiro de Apresentação — 5 Minutos
## Pipeline ETL com Azure & Databricks
> **Público:** Iniciantes | **Tom:** Didático e amigável | **Duração total estimada:** ~5 min

---

## 🟦 SLIDE 1 — Capa
**⏱️ Tempo: 0:00 – 0:20 (20 segundos)**

Olá a todos! Hoje vou apresentar um projeto de pipeline ETL usando Azure e Databricks.

O objetivo é simples: mostrar como dados brutos — como uma planilha Excel — podem ser transformados em análises poderosas de forma automatizada, organizada e escalável.

Vamos começar pelo básico: **o que é ETL?**

---

## 🟦 SLIDE 2 — O que é ETL?
**⏱️ Tempo: 0:20 – 1:10 (50 segundos)**

ETL é uma sigla em inglês para **Extrair, Transformar e Carregar** dados.

Pense numa analogia simples de cozinha:

- O **E de Extract** é como ir ao mercado buscar os ingredientes — pegamos os dados de onde eles estão: planilhas Excel, bancos SQL, APIs.

- O **T de Transform** é como lavar, cortar e temperar — organizamos, limpamos e validamos os dados para que fiquem prontos para uso.

- E o **L de Load** é como servir o prato pronto na mesa — os dados tratados são salvos em um local centralizado chamado **Data Lake**, pronto para análises.

Sem esse processo, os dados ficam crus, desorganizados e difíceis de usar.

---

## 🟦 SLIDE 3 — Arquitetura da Solução
**⏱️ Tempo: 1:10 – 2:00 (50 segundos)**

Agora veja como as ferramentas do Azure se encaixam nessa arquitetura:

O fluxo começa na **origem do dado** — pode ser um arquivo Excel com a DRE de uma empresa, como a Magazine Luiza.

Em seguida, o **Azure Data Factory** atua como o maestro: ele orquestra o processo, copiando os dados para o Data Lake de forma automática.

O **Azure Data Lake Storage** armazena esses dados brutos na chamada **camada Bronze**.

Depois, o **Databricks com Spark** lê esses dados, faz as transformações e os salva em uma camada mais refinada.

Por fim, ferramentas como o **Power BI** consomem os dados prontos para gerar visualizações e relatórios.

Cada ferramenta tem uma responsabilidade clara — isso é o que torna o processo confiável.

---

## 🟦 SLIDE 4 — Camadas Bronze, Silver e Gold
**⏱️ Tempo: 2:00 – 2:45 (45 segundos)**

Um dos conceitos mais importantes desse projeto é a organização do Data Lake em três camadas:

**Bronze** é onde os dados chegam exatamente como foram extraídos, sem nenhum tratamento. É a matéria-prima.

**Silver** é onde o Databricks entra em ação: os dados são limpos, padronizados, duplicatas removidas, erros corrigidos.

**Gold** é a camada final: dados já calculados, agregados e prontos para análise. Por exemplo: Margem Bruta, EBIT e Margem Líquida já calculados por ano.

Essa separação garante rastreabilidade — sempre podemos voltar ao dado original se algo der errado.

---

## 🟦 SLIDE 5 — Databricks e Spark
**⏱️ Tempo: 2:45 – 3:30 (45 segundos)**

No Databricks, usamos **Python com PySpark** para fazer as transformações.

O código é simples:

1. Criamos uma sessão Spark;
2. Lemos os dados da camada Bronze;
3. Aplicamos limpeza — como remover espaços e padronizar nomes de contas contábeis;
4. Calculamos indicadores financeiros, como a margem bruta;
5. E salvamos o resultado na camada Gold.

O que torna o Spark poderoso é que ele processa grandes volumes de dados de forma distribuída — funciona bem tanto com 1 mil linhas quanto com 1 bilhão de linhas.

---

## 🟦 SLIDE 6 — Orquestração com Azure Data Factory
**⏱️ Tempo: 3:30 – 4:15 (45 segundos)**

Mas quem garante que esse processo aconteça automaticamente, todo dia?

É o **Azure Data Factory!**

Ele funciona como um maestro de orquestra: define quando cada etapa começa, em que ordem, e o que fazer se algo falhar.

A pipeline segue este fluxo:
1. Um **Trigger** dispara o processo — por exemplo, todo dia às 6h da manhã;
2. Uma **activity de Copy Data** copia os arquivos para o Data Lake;
3. O **Notebook do Databricks** é executado automaticamente;
4. E no final, uma etapa de **validação** verifica se tudo correu bem — se não, a equipe recebe um alerta por e-mail.

Tudo isso sem ninguém precisar clicar em nada manualmente.

---

## 🟦 SLIDE 7 — Boas Práticas
**⏱️ Tempo: 4:15 – 4:45 (30 segundos)**

Algumas dicas rápidas para quem vai implementar isso em produção:

Em **organização**: nomeie pastas e tabelas de forma clara, e separe os ambientes de desenvolvimento e produção.

Em **performance**: use o formato Parquet — ele é muito mais eficiente que CSV para grandes volumes.

Em **custo**: desligue os clusters do Databricks quando não estiverem em uso — eles cobram por tempo de execução.

Em **segurança**: use o Azure Key Vault para guardar senhas e configure permissões de acesso para cada perfil de usuário.

---

## 🟦 SLIDE 8 — Conclusão
**⏱️ Tempo: 4:45 – 5:00 (15 segundos)**

Para encerrar:

Uma pipeline ETL moderna não é só tecnologia — é uma mudança de mentalidade.

Saímos de planilhas manuais e processos frágeis para um fluxo automatizado, confiável e escalável.

Com **Azure Data Factory, Data Lake e Databricks**, qualquer empresa pode transformar dados brutos em decisões de negócio de forma eficiente.

O próximo passo é você colocar a mão na massa — o Azure oferece créditos gratuitos para começar hoje!

**Obrigado!** 🚀

---

## 📋 Resumo de Tempos

| Slide | Tema | Tempo |
|-------|------|-------|
| 1 | Abertura | 0:00 – 0:20 |
| 2 | O que é ETL? | 0:20 – 1:10 |
| 3 | Arquitetura | 1:10 – 2:00 |
| 4 | Camadas Bronze/Silver/Gold | 2:00 – 2:45 |
| 5 | Databricks + Spark | 2:45 – 3:30 |
| 6 | Azure Data Factory | 3:30 – 4:15 |
| 7 | Boas Práticas | 4:15 – 4:45 |
| 8 | Conclusão | 4:45 – 5:00 |

---

## 🎤 Dica para Gravar em Áudio

Para converter esse roteiro em áudio, acesse:
- **ElevenLabs** (elevenlabs.io) → Cole o texto, escolha uma voz em português, exporte como MP3
- **Microsoft Azure TTS** → Disponível no portal Azure, ótima qualidade em PT-BR
- **Google Text-to-Speech** → Gratuito e simples de usar
