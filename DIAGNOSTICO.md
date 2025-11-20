# Diagnóstico do formulário de triagem familiar

## Problemas de alinhamento com requisitos
- **Elegibilidade não baseada em critérios USCIS:** A lógica de funil considera "status_regular" como turista/estudante/LPR/cidadão, mas categorias de preferência familiar dependem do status do patrocinador (cidadão ou LPR) e do grau de parentesco imediato, não de visto de entrada. Isso pode qualificar indevidamente visitantes ou estudantes como casos de alta prioridade.【F:index.html†L283-L315】
- **Ausência de distinção entre peticionário e beneficiário:** As opções de motivo ("peticionar" vs. "ser_peticionado") não influenciam a classificação nem verificam se quem preenche é o parente qualificado (cidadão/LPR), diferindo das orientações do USCIS para preferências familiares.【F:index.html†L70-L107】【F:index.html†L283-L315】
- **Validação parcial das respostas abertas:** Os campos de texto em "Outros" são exigidos, mas a descrição do caso (Etapa 3) não captura detalhes específicos pedidos pelo USCIS (status do patrocinador, categoria F1/F2A/F2B/F3/F4, presença nos EUA vs. processo consular), limitando a assertividade do diagnóstico.【F:index.html†L106-L117】【F:index.html†L283-L315】

## Questões de UX/fluxo
- **Botão "Próximo" da Etapa 2 não começa desabilitado:** O atributo `disabled` não está definido no HTML, permitindo avançar sem seleção até que o alerta bloqueie, o que causa fricção em dispositivos móveis.【F:index.html†L100-L103】
- **CTA duplicado e pouco contextualizado:** Há um CTA de agendamento antes do envio (Etapa 4) e novos CTAs na tela de resultado; a falta de diferenciação pode confundir usuários sobre quando concluir o formulário.【F:index.html†L146-L160】【F:index.html†L292-L315】

## Riscos para acurácia
- **Não uso da localização no funil:** O campo "Está dentro ou fora" é coletado, mas nunca influencia a qualificação ou a mensagem de próximos passos (processo consular vs. ajuste de status), reduzindo a utilidade estratégica da pergunta.【F:index.html†L37-L58】【F:index.html†L283-L315】
- **Webhook placeholder sem tratamento:** A URL "SEU_LINK_DO_WEBHOOK" permanece vazia e erros são apenas logados no console, podendo descartar leads sem aviso ao operador.【F:index.html†L318-L333】

## Recomendações
1. Reescrever a lógica de priorização usando o status do patrocinador (cidadão/LPR), parentesco imediato e categorias de preferência (F1, F2A/B, F3, F4) conforme USCIS.
2. Incluir pergunta explícita sobre quem peticiona (cidadão/LPR) e se o beneficiário está dentro/fora dos EUA para orientar ajuste de status vs. via consular.
3. Habilitar/Desabilitar botões conforme preenchimento para evitar alertas modais.
4. Registrar fallback do webhook (toast ou mensagem de erro) e capturar o link real antes de produção.
