# Simulação de Ransomware em Python (Uso Educacional)

> ⚠️ **Aviso:** Este projeto foi desenvolvido em ambiente 100% controlado para fins estritamente educacionais, como parte de um desafio da DIO. Não utilize estes scripts em arquivos reais, sistemas de terceiros ou sem autorização expressa.

## Sobre o Projeto

Este projeto simula, de forma controlada e didática, o funcionamento prático de um **Ransomware** em Python: criptografar arquivos de uma pasta de teste, gerar uma nota de resgate e, posteriormente, reverter o processo utilizando a chave correta. A implementação utiliza a biblioteca `cryptography` (módulo `Fernet`) para realizar a criptografia simétrica dos dados, com o objetivo de estudar como esse tipo de ameaça atua e como se defender dela.

## Objetivos do Desafio

- **Compreender o funcionamento prático** de um ransomware (criptografia de arquivos, geração de chave e nota de resgate).
- **Identificar como esse malware explora vulnerabilidades e brechas humanas**, como engenharia social e execução de arquivos não confiáveis.
- **Programar scripts simples em Python** simulando o ataque e a recuperação em ambiente controlado.
- **Refletir sobre estratégias de defesa e prevenção** contra malwares (prevenção, detecção, monitoramento e recuperação).
- **Documentar o experimento no GitHub** como portfólio técnico em cibersegurança.

## Estrutura dos Arquivos

- `ransoware.py` — Localiza arquivos fictícios na pasta de teste, gera a chave de criptografia, criptografa os dados e cria a nota de resgate.
- `descriptografar.py` — Lê a chave salva e reverte a criptografia, restaurando os arquivos de teste ao estado original.
- `chave.key` — Armazena a chave simétrica Fernet necessária para descriptografar os arquivos (gerado durante a execução).
- `LEIA ISSO` — Nota de resgate gerada durante a simulação do ataque.
- `test_files/` — Diretório isolado contendo exclusivamente arquivos fictícios usados na simulação.
- `imagens/` — Capturas de tela demonstrando cada etapa do teste.

## Como Funciona (Passo a Passo)

1. **Criptografia e Nota de Resgate:**  
   Ao executar o script em ambiente isolado, os arquivos dentro de `test_files/` são lidos, criptografados e sobrescritos com conteúdo ilegível, sendo gerada a confirmação da execução e a nota de resgate (`LEIA ISSO`).

   ![Confirmação de criptografia](imagens/Confirma%C3%A7%C3%A3o%20de%20criptografia.png)

   ![Dados encriptografados](imagens/Dados%20encriptografados.png)

   ![Mensagem de resgate](imagens/Mensagem%20de%20resgate.png)

2. **Chave de Criptografia:**  
   O arquivo `chave.key` guarda a chave simétrica gerada pelo `Fernet`. Sem ela, não é possível reverter a criptografia realizada no passo anterior.

   ![Chave key](imagens/chave%20key.png)

3. **Descriptografia:**  
   Ao rodar o script de recuperação usando a mesma chave, o conteúdo original de cada arquivo em `test_files/` é restaurado.

   ![Dados descriptografados](imagens/Dados%20descriptografados.png)

## Vulnerabilidades e Brechas Exploradas

- **Brechas humanas (Engenharia Social):** E-mails falsos, anexos maliciosos, senso de urgência artificial e links enganosos levam o usuário a executar arquivos sem validação prévia.
- **Brechas técnicas e operacionais:** Sistemas desatualizados, execução de scripts sem controle de procedência e uso de contas com privilégios elevados ampliam o impacto caso o malware seja executado.

## Como Executar em Ambiente de Teste

1. Instale a biblioteca necessária:
   ```bash
   pip install cryptography
   ```
