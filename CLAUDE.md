# Extrator de Contatos — Google Maps

Pipeline de prospecção B2B local (Grande São Paulo). Extrai negócios do
Google Maps e enriquece com e-mail/WhatsApp a partir do site de cada um.

## Stack
- Python 3.10+ / venv
- Descoberta+detalhes: (Outscraper OU Places API — a definir)
- Enriquecimento: httpx + selectolax (crawl do site → e-mail/WhatsApp)
- Saída: CSV/Excel; storage opcional Supabase
- Ativação: n8n + Evolution API

## Regras
- Nunca commitar .env nem dados de leads (já no .gitignore)
- LGPD: registrar origem do dado e prever opt-out desde já
- Normalizar telefone e deduplicar por telefone+domínio

## Convenções de código
- Type hints sempre; funções pequenas e testáveis
- Variáveis e comentários em português
