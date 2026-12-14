# Assistant notes de frais intelligent

Projet fil rouge de montée en compétences low-code / no-code / IA.
Le salarié photographie son ticket, l'IA lit les montants, le manager valide,
la comptabilité reçoit son export et le salarié est prévenu du remboursement.

## Outils
| Brique | Outil | Dossier |
|---|---|---|
| Données (mini-ERP) | Google Sheets | `data/` |
| Appli du salarié | AppSheet | `appsheet/` |
| Validation manager | Power Apps + Power Automate | `power-platform/` |
| Orchestration | n8n | `n8n/` |
| Lecture IA des tickets | Agent IA (n8n) | `agent/` |
| Questions en langage naturel | Serveur MCP | `mcp-server/` |
| Documentation, schémas, captures | | `docs/` |

## Flux principal
Photo du ticket (AppSheet) → lecture et contrôle IA (n8n) → note « À valider »
→ validation manager / compta (Power Automate) → « Validée »
→ e-mail de remboursement + export du mois (n8n) → questions à l'agent IA (MCP).

## Avancement
- [ ] Semaine 1 : socle + AppSheet
- [ ] Semaine 2 : Power Platform
- [ ] Semaine 3 : n8n
- [ ] Semaine 4 : agent IA + MCP
- [ ] Semaine 5 : démo d'entretien
