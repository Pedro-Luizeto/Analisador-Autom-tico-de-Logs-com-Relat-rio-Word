<h1 align="center">📊 Analisador Automático de Logs</h1>

<p align="center">
  Analise arquivos de log e gere relatórios organizados em Word.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10 ou superior">
  <img src="https://img.shields.io/badge/Relat%C3%B3rio-Word%20%7C%20DOCX-2B579A?logo=microsoftword&logoColor=white" alt="Relatório Word">
  <img src="https://img.shields.io/badge/An%C3%A1lise-Regex-6A5ACD" alt="Análise com expressões regulares">
</p>

---

## ✨ Sobre o projeto

O **Analisador Automático de Logs** é um programa em Python que lê arquivos de log de servidor, identifica os dados de cada registro e cria um relatório formatado em Word (`.docx`).

A extração é feita com **expressões regulares**. Os registros são agrupados por data e nível para facilitar a leitura dos resultados.

## 🚀 Funcionalidades

- Identifica data, hora, nível e mensagem de cada registro.
- Conta ocorrências de `INFO`, `ERROR`, `WARNING` e `DEBUG`.
- Lista todas as mensagens de erro com data e hora.
- Cria uma tabela com os totais diários por nível de log.
- Informa no relatório quais linhas não corresponderam ao formato esperado.
- Salva o relatório com a data de geração no nome do arquivo.

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| Python 3.10+ | Leitura e análise dos arquivos |
| Expressões regulares | Extração dos campos dos registros |
| `python-docx` | Criação do documento Word |

## 📁 Arquivos do projeto

```text
analisador/
├── analisador_logs.py
├── requirements.txt
├── README.md
└── relatorios/
    └── relatorio_logs_AAAA-MM-DD.docx
