# model-repo

Publieke kopieën van de modellen die MailMind lokaal gebruikt (ADR-017), zodat de Docker-build ze zonder token kan downloaden.

- Elke specificatie in `models/` wordt door de workflow `release.yml` één release.
- De bestanden komen van een vastgezette revisie op Hugging Face en worden gecontroleerd tegen de sha256 in de specificatie.
- Een bestaande release wordt nooit aangepast. Een nieuw model krijgt een nieuwe specificatie en een nieuwe tag.

| Tag | Model | Licentie |
|-----|-------|----------|
| `model-e5-small-int8-v1` | `multilingual-e5-small`, int8 ONNX (transformers.js-export), 384 dimensies | MIT |
