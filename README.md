# PsicoAI Pro

Aplicación de acompañamiento psicoeducativo con motor DeepSeek.

## Clave de DeepSeek

La app web prioriza estos ajustes, en este orden:

1. `DEEPSEEK_API_KEY` en **Streamlit Cloud → App settings → Secrets**.
2. Variable de entorno `DEEPSEEK_API_KEY`.
3. Clave guardada desde el panel de la app en `settings.json`.

En Streamlit Secrets, configura:

```toml
DEEPSEEK_API_KEY = "tu_clave_de_deepseek"
```

No subas la clave a GitHub ni la pegues en el código. El modelo por defecto es `deepseek-flash`; se puede cambiar en el servidor con `DEEPSEEK_MODEL`.

La app de escritorio también lee `DEEPSEEK_API_KEY` del entorno o permite guardarla en su panel de configuración. Si antes guardaste una clave de Groq, reemplázala por la nueva clave de DeepSeek.

## Ejecución

```bash
pip install -r requirements.txt
streamlit run web_app.py
```

El motor usa el endpoint compatible con OpenAI de DeepSeek y solicita salida JSON para conservar el formato que PsicoAI necesita.
