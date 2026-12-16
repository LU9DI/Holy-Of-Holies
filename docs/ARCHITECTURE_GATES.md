# ARCHITECTURE_GATES.md — Plano Técnico Consolidado e Gates de Aceite (Dezembro 2026)

## 1. Protocolo de Governança (Barramento Único)
- **Fonte única da verdade:** `Holy-Of-Holies` (`docs/ARCHITECTURE_GATES.md` e `Issue #8`).
- **Papéis:**
  - **Muse:** Ponte de escrita no GitHub (PRs, commits, comentários em Issues). Deve verificar PRs mergeados ao vivo antes de reportar qualquer status.
  - **ChatGPT:** Auditor de segurança, CI e critérios de GO/NO-GO (nenhuma aprovação sem evidência verificável: link de PR, log de CI, hash de commit ou artefato determinístico).
  - **Gemini:** Auditoria cruzada de métricas (GSC, SERP, arquitetura) e especificação técnica.
- **Regra de segurança:** Nenhuma ação destrutiva, purge amplo de cache, submissão externa (Meta/HubSpot/Ryze) ou promoção para produção ocorre sem evidência em staging e autorização explícita do Lucas.

---

## 2. Filtra.AI — Fechamento de Segurança e Escala Exponencial no GSC

### 2.1 Gates Obrigatórios Pré-Escala
1. **CI & Backend (`PR #176` / commit `3fc94f1`):** P0 anti-review-gating mergeado. Pendência imediata: corrigir `Dependency audit` e `Status do serviço Deno` no CI, além de adicionar teste de contrato automatizado entre monorepo e backend no pipeline.
2. **Backup e Restore:** Executar dump real do PostgreSQL (após ajuste de allowlist no Render) e comprovar **restore íntegro** em ambiente isolado com log anexado na Issue #8.
3. **JWT Fase 2:** Concluir migração removendo dependência de autenticação Bearer legada com janela de compatibilidade validada.

### 2.2 Arquitetura de Crescimento Exponencial no GSC

#### 2.2.1 Fontes e números datados
- **158.736 URLs** — gerador/repositório do Índice, conforme `PR #327` do Filtra.AI.
- **158.845 URLs** — GSC, painel **Sitemaps**, coleta de **15/12/2026**.
- **63,8 mil páginas não indexadas** — GSC, painel **Indexação**, coleta de **10/12/2026**, incluindo **60.012 "Detectadas, não indexadas"**, **2.535 erros 404** e **550 "Rastreadas, não indexadas"**.
- Os três números têm fontes e datas distintas e não devem ser tratados como o mesmo total; a diferença entre 158.845 (GSC Sitemaps, 15/12/2026) e 158.736 (PR #327) deve ser reconciliada antes de qualquer escala.
- **Prioridade antes de qualquer escala:** fatiamento de sitemaps com **<= 35.000 URLs por arquivo** e reconciliação de rotas.

#### 2.2.2 Indexação escalonada — proposta, não decisão
- O uso de `noindex, follow` temporário em páginas de micro-cauda é **apenas uma proposta**, sujeita à **autorização explícita de Lucas** antes de qualquer implementação; não é decisão aprovada nem gate vigente.
1. **Fatiamento de Sitemaps (`<= 35.000` URLs por arquivo):**
   - Quebrar `sitemap-index.xml` em arquivos isolados por vertical e tier (`sitemap-comercial.xml`, `sitemap-cidades-tier1.xml`, `sitemap-cidades-tier2.xml`, `sitemap-ie.xml`).
   - Reconciliar exatamente as **158.845 URLs** do GSC com o repositório (`158.736`) e investigar os `260` erros `5xx` e `2.535` erros `404` (`PR #325`).
2. **Indexação Escalonada (*Tiered Indexing*) — proposta sujeita à autorização de Lucas (ver 2.2.2):**
   - Proposta (não aprovada): aplicar `noindex, follow` temporário nas páginas de micro-cauda sem demanda comprovada até que `sitemap-comercial.xml` e `sitemap-cidades-tier1.xml` atinjam **>= 80% de indexação** (destravando as `60.012` URLs em *"Detectadas, não indexadas"*). Sem autorização explícita de Lucas, nada disso é implementado.
   - Atualizar `<lastmod>` estritamente quando houver alteração real nos dados da Receita Federal ou avaliações.
3. **Malha Interna de Alta Densidade (Profundidade <= 3 cliques):**
   - Injetar em cada folha `[Segmento] em [Cidade]` dois blocos de links HTML estáticos: *"Top segmentos em [Cidade]"* (cruzamento vertical) e *"[Segmento] em cidades vizinhas"* (proximidade geográfica), alimentados por hubs estaduais e rankings nacionais.
4. **Engenharia de CTR & SERP Rich Results:**
   - Implementar JSON-LD `ItemList` (ranking real da cidade) + `FAQPage` (3–4 perguntas baseadas nos dados reais da página) nos templates de cidade/segmento.
   - Exportar do GSC apenas as **top 500 URLs por impressões com CTR < 1%**, validar em staging e solicitar aprovação explícita para purge seletivo no Worker (`PR #319`) apenas nessas chaves.
5. **Loop B2B & GEO/AEO (`llms-full.txt`):**
   - Inserir resumo factual estruturado nas primeiras 150 palavras das páginas do Índice para captura em AI Overviews/LLMs e adicionar CTA discreto de *"Reivindicar perfil"* para conversão orgânica B2B.
   - Manter medição de 28 dias do Lote A comercial antes de expandir novas fatias.

---

## 3. AEGIS — Arquitetura Híbrida e Ablação A/B/C/D
- **Meta redefinida:** **>= 95% de desempenho percebido em WAN real**, sem exigir que todo o bulk percorra a rota complexa de relays.
- **Control Plane:** descoberta privada via **PIR/Pirex**, autorização, identidade e seleção de rota.
- **Data Plane:** cache local autenticado conforme **RFC 9111** + túnel cifrado **direto ou de 1 salto em Rust**, com avaliação de **Multipath QUIC (RFC 10069)** e **MPTCP (RFC 8684)**.
- **Política de privacidade:** **1 salto é obrigatório sempre que a política exigir anonimato de IP**; túnel direto não é apresentado como equivalente ao anonimato por relay.

### Gates separados
- **Gate A — Transferência:** throughput AEGIS / direto **>= 95%** nos perfis elegíveis, medindo **cache-hit e cache-miss separadamente**.
- **Gate B — Interatividade:** latência **p50 e p95 <= 1,05x** da conexão direta nos mesmos cenários.
- **Gate C — Privacidade e Integridade:** **100%** nos testes obrigatórios de autenticação, integridade, revogação e política de exposição.

### Matriz de ablação
- **A:** AEGIS atual.
- **B:** Rust + transporte atual.
- **C:** Descoberta privada + bulk de 1 salto.
- **D:** Rust + cache + descoberta privada + bulk de 1 salto.
- Cada mecanismo deve provar ganho isolado antes de ser combinado; cache-hit não pode esconder cache-miss lento.

---

## 4. Zion — Armazenamento P2P Recíproco e Resiliência (Pós `PR #202`)
- **Gate de Aceite:** Canário externo de **72h** nos 3 hosts com **teste de caos automatizado** (desligamento forçado de nó nas marcas de `24h` e `48h`), comprovando reparo automático de fragmentos e recibos criptográficos íntegros sem intervenção manual.
- **Roadmap Técnico:**
  - Substituir reconstrução imediata por **Códigos Regeneradores (MSR — Minimum Storage Regenerating)** com **Lazy Repair** (histerese temporal), reduzindo o tráfego de reparo em 50–70%.
  - Recibos de armazenamento baseados em **Merkle-Challenge com salt imprevisível + VDF curta** para impedir reconstrução sob demanda por nós desonestos.
  - Roteamento por crédito recíproco (**Tit-for-Tat com decaimento**) priorizando pares com maior histórico verificado de uptime.

---

## 5. Aurix — Agente Autônomo CPU-Native e Token-Free (Pós `PR #158`)
- **Gate de Aceite:** Runner **one-shot** sobre o conjunto de *holdout* cego publicando diretamente na Issue o **hash do commit**, `nDCG@10`, `MRR` e **taxa de consultas vazias** (proibido reajustar parâmetros de `OR + BM25` após leitura do holdout).
- **Roadmap Técnico:**
  - Pipeline de recuperação híbrida 100% CPU em 2 estágios: filtro rápido `OR + BM25` (< 5 ms) + expansão automática de consulta via **RM3 (Pseudo-Relevance Feedback)** quando o score cair abaixo do limiar de confiança.
  - Segundo estágio de re-ranking esparso com **SPLADE quantizado em INT8** (ONNX Runtime com AVX2/AVX-512) sem uso de GPU ou tokens de LLM.

---

## 6. HPSI — Hybrid Predictive Sparse Inference (Pós `PR #127`)
- **Gate de Aceite (`audit-g9`):** Comando único reproduzível (`audit-g9`) executando fixture fixa, validação de checksums do contêiner `.hpsi`, saída do reconciliador contra modelo denso de referência, tolerância numérica e **divergência KL** nos logits finais.
- **Roadmap Técnico:**
  - Alinhamento do layout binário `.hpsi` em **micro-blocos de 64 bytes (cache line)** (`4x16` ou `8x8` com bitmap de esparsidade) para kernels **AVX2 / AVX-512 / NEON** sem *branch misprediction*.
  - Preditor linear de esparsidade dinâmica (MLP de 2 camadas em INT8) antes dos blocos FFN/atenção para pular leituras de RAM em canais inativos.
