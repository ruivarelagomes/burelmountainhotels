# Burel Mountain Hotels · Hub do projeto

Site estático (Vercel) com tudo o que o cliente vê:

| Pasta | O quê |
| --- | --- |
| `/` | Hub: peças, versões e registo de alterações (`hub.json`) |
| `/calendario/` | Calendário do projeto (`calendario/data.json`) |
| `/prototipos/csl/`, `/prototipos/cpd/` | Protótipos navegáveis |
| `/prototipo-csl-1/` | Apresentação do protótipo CSL parte 1 |
| `/look-and-feel/` | Apresentação Look & Feel (CSL e CPD), com `look-and-feel.pdf` |
| `/arquivo/` | Versões anteriores (cópias congeladas) |

## Como publicar uma nova versão

1. **Arquivar a versão atual:** copiar a pasta para `arquivo/<nome>/<versão atual>/`.
   Exemplo: `prototipos/csl/` → `arquivo/prototipo-csl/v1/`.
2. **Substituir** a pasta original pela versão nova. O link do cliente não muda.
3. **Atualizar `hub.json`** nesse item:
   - no `historico` da versão que sai, acrescentar `"url": "arquivo/prototipo-csl/v1/"`;
   - acrescentar a nova: `{"versao": "V2", "data": "AAAA-MM-DD", "nota": "O que mudou, numa frase."}`.
   No hub, cada peça mostra a versão atual numa linha; as anteriores aparecem como links por baixo.
4. **Registo:** acrescentar uma entrada no topo de `registo` em `hub.json` e subir o `versao` do hub.
5. **Commit** com a versão na mensagem (ex.: `Protótipo CSL V2: …`).

O link da versão atual é sempre o mesmo; as antigas ficam acessíveis em "Versões anteriores".
