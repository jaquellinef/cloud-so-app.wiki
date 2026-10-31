# 🛠️ Solução de Problemas e FAQ

### 1. Erro: `MODULE_NOT_FOUND`
* **Causa:** O repositório ou o Windows salvou o arquivo principal com a extensão `.js.txt`.
* **Solução:** Certificar-se de que o arquivo na raiz chama-se estritamente `server.js`.

### 2. Erro: `EADDRINUSE: address already in use :::3000`
* **Causa:** Outro processo já está utilizando a porta 3000.
* **Solução:**
  * No Windows: `stop-process -id (get-netstat -port 3000).processid`
  * No Linux/macOS: `npx kill-port 3000`

### 3. Erro no Git Push: `non-fast-forward`
* **Causa:** O GitHub possui commits que não estão na sua máquina local.
* **Solução:**
  ```bash
  git pull origin main --rebase
  git push -u origin main
  ```

### 4. Como atualizar as métricas automaticamente sem recarregar a página?
* O arquivo `public/app.js` consome o endpoint REST `/api/metrics` a cada 5 segundos utilizando a função `setInterval(fetchMetrics, 5000)`.