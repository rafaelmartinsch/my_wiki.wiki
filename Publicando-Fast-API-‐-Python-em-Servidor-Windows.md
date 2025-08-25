# 🚀 Guia de Configuração da API FastAPI no Windows

Este guia apresenta três métodos para rodar uma API **FastAPI (ou qualquer app Python)** em **Windows**:

1. **Hospedando no IIS usando wfastcgi**  
2. **Executando como serviço do Windows usando Waitress + SC**  
3. **Executando como serviço do Windows usando Waitress + NSSM (Recomendado)**  

---

## 🔹 Preparação do Ambiente

### Criar ambiente virtual
```powershell
python -m venv venv
venv\Scripts\activate
```

### Corrigir erro de execução de scripts (caso ocorra)
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Instalar dependências
```powershell
pip install -r requirements.txt
```

---

## 🔹 1. Configuração no IIS com wfastcgi

### Instalar e ativar o wfastcgi
```powershell
pip install wfastcgi
python -m wfastcgi enable
```

### Configuração no IIS
1. Abra o **IIS Manager**.  
2. Crie um **Application Pool** configurado para **No Managed Code**.  
3. Crie um novo **Site** ou configure em um existente.  
4. Configure o **Handler Mapping** para `.py` usando `wfastcgi.py`.  
5. No diretório da API, crie o arquivo `web.config`:

```xml
<configuration>
  <system.webServer>
    <handlers>
      <add name="Python FastCGI"
           path="*"
           verb="*"
           modules="FastCgiModule"
           scriptProcessor="C:\caminho\da\api\venv\Scripts\python.exe|C:\caminho\da\api\venv\Lib\site-packages\wfastcgi.py"
           resourceType="Unspecified"
           requireAccess="Script" />
    </handlers>
    <fastCgi>
      <application
        fullPath="C:\caminho\da\api\venv\Scripts\python.exe"
        arguments="C:\caminho\da\api\venv\Lib\site-packages\wfastcgi.py"
        maxInstances="4"
        idleTimeout="30"
        activityTimeout="600"
        requestTimeout="600" />
    </fastCgi>
  </system.webServer>
</configuration>
```

6. Reinicie o IIS:
```powershell
iisreset
```

✅ Sua API estará disponível no IIS.

---

## 🔹 2. Configuração com Waitress + Serviço via SC

### Instalar Waitress
```powershell
pip install waitress
```

No arquivo principal da API (`app.py` ou similar), adicione:

```python
from waitress import serve
from my_api import app  # importe sua instância do FastAPI

if __name__ == "__main__":
    serve(app, host="0.0.0.0", port=8000)
```

### Criar script de inicialização
Crie `start_api.bat` dentro do diretório da API:

```bat
@echo off
cd /d C:\caminho\da\api
call venv\Scripts\activate
python app.py >> api.log 2>&1
```

> A saída e erros serão salvos no arquivo `api.log`.

### Registrar serviço no Windows
```powershell
sc create FastAPIService binPath= "C:\caminho\da\api\start_api.bat" start= auto
```

### Gerenciar serviço
```powershell
sc start FastAPIService
sc stop FastAPIService
sc delete FastAPIService
```

---

## 🔹 3. Configuração com Waitress + NSSM (Recomendado)

O **NSSM (Non-Sucking Service Manager)** é mais confiável para rodar Python como serviço.

### Instalar NSSM
1. Baixe em: [https://nssm.cc/download](https://nssm.cc/download)  
2. Copie `nssm.exe` para `C:\nssm\nssm.exe`.

### Criar serviço
Execute no PowerShell:
```powershell
C:\nssm\nssm.exe install FastAPIService
```

Na janela:
- **Path:**  
  `C:\caminho\da\api\venv\Scripts\python.exe`
- **Arguments:**  
  `C:\caminho\da\api\app.py`
- **Startup directory:**  
  `C:\caminho\da\api`

### Configurar logs no NSSM
1. Clique na aba **I/O**.  
2. Em **Output (stdout)** coloque:  
   `C:\caminho\da\api\logs\output.log`  
3. Em **Error (stderr)** coloque:  
   `C:\caminho\da\api\logs\error.log`  

### Gerenciar serviço
```powershell
nssm start FastAPIService
nssm stop FastAPIService
nssm restart FastAPIService
nssm remove FastAPIService confirm
```

---

## ✅ Conclusão

- **Opção 1 (IIS + wfastcgi):** ideal para ambientes corporativos com IIS.  
- **Opção 2 (Waitress + SC):** simples, mas menos robusta.  
- **Opção 3 (Waitress + NSSM):** mais estável e recomendada para produção.  

👉 Recomendação: **usar a opção 3 (NSSM)** com logs configurados, para facilitar manutenção e monitoramento.
