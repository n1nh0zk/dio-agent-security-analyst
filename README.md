# DIO Agent — Security Analyst Multidisciplinar

Projeto desenvolvido a partir do [DIO Agent](https://github.com/digitalinnovationone/dio-agent), como parte do desafio prático da Digital Innovation One (DIO).

O objetivo foi evoluir o agente por meio da criação de uma nova especialização em Cibersegurança, utilizando skills, arquivos de conhecimento e instruções de comportamento para ampliar suas capacidades de análise de segurança.

## 1. Especialização do agente

A especialização escolhida por mim foi **Security Analyst Multidisciplinar**, com foco em diferentes áreas da segurança da informação:

- **Application Security (AppSec):** análise de código-fonte, APIs, autenticação e vulnerabilidades como SQL Injection.
- **Infraestrutura e Redes:** análise de serviços expostos, configurações e hardening.
- **Cloud Security:** análise de configurações e alertas de segurança em ambientes de nuvem.
- **Threat Intelligence e OSINT:** investigação e contextualização de ameaças.
- **Análise de riscos:** identificação de impactos e recomendações de mitigação.

A escolha foi motivada graças ao meu interesse em Cibersegurança e pela intenção de desenvolver um agente capaz de auxiliar na investigação de vulnerabilidades, interpretação de evidências e aplicação de medidas corretivas.

## 2. Arquivos criados e alterados

Para implementar a especialização, foram realizadas as seguintes alterações:

| Arquivo | Descrição |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Nova skill com instruções para análise de vulnerabilidades, investigação de evidências e recomendações de correção. |
| `skills/vulnerability-analysis/README.md` | Documentação da nova skill, apresentando sua finalidade e funcionamento. |
| `agent/knowledge/security-basics.md` | Novo arquivo de conhecimento com fundamentos de segurança, vulnerabilidade, ameaça, risco, tríade CIA e boas práticas. |
| `agent/persona.md` | Atualização da persona para incorporar a especialização em Security Analyst Multidisciplinar. |
| `AGENTS.md` | Atualização das instruções gerais para registrar e orientar a utilização da nova skill. |

## 3. Execução no harness

O agente foi executado utilizando o harness do projeto DIO Agent, com o Hermes Agent como ambiente de execução.

Durante os testes, foram realizadas solicitações diretamente ao agente para verificar a aplicação da nova especialização e o comportamento das instruções adicionadas.

O harness permitiu testar a integração entre a persona, os arquivos de conhecimento e a nova skill de análise de vulnerabilidades.

## 4. Melhoria escolhida

### Context-Aware Security Analysis — Evidence Before Conclusion

A principal melhoria implementada foi uma abordagem de análise de segurança baseada em evidências e contexto.

O objetivo é evitar conclusões precipitadas, impedindo que qualquer configuração suspeita ou serviço exposto seja automaticamente classificado como uma vulnerabilidade confirmada.

Com essa melhoria, o agente deve:

- Analisar as evidências disponíveis antes de concluir uma investigação.
- Diferenciar vulnerabilidades confirmadas de hipóteses e suspeitas.
- Solicitar informações adicionais quando o contexto for insuficiente.
- Considerar o ambiente e a criticidade do ativo analisado.
- Recomendar medidas práticas de correção.
- Verificar se a vulnerabilidade foi efetivamente mitigada.

### Validação prática

A melhoria foi avaliada por meio de três cenários:

1. **Identificação de SQL Injection:** análise de uma aplicação Python (`app.py`) com uma consulta SQL construída por concatenação de strings, identificando a vulnerabilidade e explicando seus impactos.

2. **Validação da correção:** nova análise após a implementação de consultas parametrizadas, verificando se a falha havia sido mitigada.

3. **Análise contextual de infraestrutura:** apresentação de um cenário envolvendo um servidor Ubuntu conectado à internet, verificando se o agente solicitava informações sobre o ambiente e o escopo da análise antes de recomendar procedimentos.

## 5. Resultado

A evolução do DIO Agent resultou em um agente com especialização em Cibersegurança, capaz de auxiliar em análises técnicas de diferentes ambientes e aplicações.

A implementação demonstra como a combinação de skills, arquivos de conhecimento e instruções de comportamento pode ampliar as capacidades de um agente de IA, mantendo sua proposta educacional.

---

**Projeto desenvolvido para fins educacionais e de portfólio.**

**Autor:** Gemerson Simoes

**Projeto-base:** [Digital Innovation One — DIO Agent](https://github.com/digitalinnovationone/dio-agent)
