## 🔐 Troubleshooting: Autenticação e Erro 403 (Permission Denied)
Este guia documenta como resolver problemas de permissão ao tentar enviar código (git push) para o repositório.

### 1. O Problema (Sintoma)
Ao tentar fazer um push ou clone, o terminal recusa a conexão e exibe mensagens de erro similares a estas:


> remote: Permission to CEJJL-Automacao/sales-points-system.git denied to (usuario).
fatal: unable to access https://github.com/...: The requested URL returned error: 403


> remote: Invalid username or token.
fatal: Authentication failed for https://github.com/...


### 2. A Causa (Por que isso acontece?)

Este erro ocorre por dois motivos principais:

1. Fim das Senhas via Terminal: Desde 2021, o GitHub não aceita mais sua senha de login (a mesma do site) para operações no terminal. É obrigatório o uso de um Personal Access Token (PAT) ou Chave SSH.

2. Cache de Credenciais: Se você trocou de token ou senha recentemente, o seu computador (especialmente macOS e Windows) pode estar "segurando" a senha antiga na memória (Keychain/Gerenciador de Credenciais) e tentando usá-la automaticamente, sem te dar chance de digitar a nova

### 3. A Solução Passo a Passo

Siga estas etapas para gerar uma nova credencial e forçar o seu computador a aceitá-la.

**Passo A: Gerar o Token de Acesso (PAT)**

1. Abra o https://github.com vá em Settings (Configurações do Perfil).

2. No menu lateral esquerdo, lá embaixo, clique em Developer settings.

3. Clique em Personal access tokens -> Tokens (classic).

4. Clique em Generate new token (classic).

5. Configure o Token:

  * **Note:** Dê um nome (Ex: Token MacBook).
  * **Expiration:** Defina conforme a política de segurança (ou "No expiration" para uso pessoal contínuo).
  * **Scopes (MUITO IMPORTANTE):** ⚠️ Marque a caixa repo (Full control of private repositories). Se não marcar isso, o token não serve para fazer push.

6. Clique em Generate token e COPIE o código que começa com ghp_....

* Guarde este código, você não conseguirá vê-lo novamente.

***

**Passo B: Atualizar a Credencial no Projeto**

Para garantir que o Git use o token novo e não a senha velha salva no seu computador, vamos atualizar a URL do repositório inserindo as credenciais diretamente.

Execute o comando abaixo no terminal, dentro da pasta do projeto:

> 📋 Comando: Substitua `SEU_USUARIO` pelo seu usuario do GitHub e `SEU_TOKEN` pelo código que você gerou.

```
git remote set-url origin https://SEU_USUARIO:SEU_TOKEN@github.com/CEJJL-Automacao/sales-points-system.git
```
*** 

**Passo C: Testar**

Tente enviar o código novamente:

```
git push origin (branch)
```
