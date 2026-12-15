# Keyloggers em Python — Estudo Educacional

Repositório de estudo sobre o funcionamento de keyloggers em Python, criado para fins de aprendizado em segurança da informação: entender como esse tipo de programa captura entradas do teclado ajuda a reconhecer, detectar e se proteger contra ele.

> ⚠️ **Aviso legal e ético:** este material é exclusivamente educacional e deve ser estudado apenas no seu próprio computador ou em ambiente de laboratório autorizado. Capturar as teclas de outra pessoa sem consentimento explícito é ilegal e antiético. Não utilize este código contra terceiros.

## O que há neste repositório

| Arquivo | Descrição |
| --- | --- |
| `code keylogger_email` | Script de estudo que registra teclas com `pynput` e demonstra o envio dos dados por e-mail com `smtplib` |
| `code keylloger` | Script de estudo que registra teclas com `pynput` e salva os dados localmente em arquivo de texto |

Ambos foram escritos durante os estudos de Python e segurança, sem estrutura de pacote e sem extensão `.py` nos nomes dos arquivos.

## Conceitos estudados

- Captura de eventos de teclado com a biblioteca `pynput`
- Tratamento de teclas especiais (espaço, enter, backspace, esc)
- Escrita de registros em arquivo de texto com codificação UTF-8
- Envio de e-mail com `smtplib` e `email.mime`
- Agendamento de tarefas recorrentes com `threading.Timer`

## Como se proteger desse tipo de ameaça

Entender o mecanismo é o primeiro passo para a defesa. Boas práticas incluem:

- Manter o sistema operacional e os aplicativos atualizados
- Usar antivírus/antimalware ativo e confiável
- Baixar programas apenas de fontes oficiais e verificar o que está sendo instalado
- Desconfiar de anexos e links inesperados, mesmo de remetentes conhecidos
- Usar autenticação em dois fatores, para que uma senha capturada não baste para acessar suas contas
- Em situações sensíveis, preferir gerenciadores de senha com preenchimento automático a digitar credenciais

## Requisitos dos scripts de estudo

- Python 3.x
- Biblioteca `pynput` (as demais, `smtplib` e `email`, fazem parte da biblioteca padrão)

## Status

Projeto de estudo concluído e mantido apenas como registro de aprendizado em segurança da informação.

## Autor

Helio — estudante de Análise e Desenvolvimento de Sistemas (ADS), em busca de oportunidades júnior em tecnologia.
