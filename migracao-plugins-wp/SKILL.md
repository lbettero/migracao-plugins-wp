---
name: migracao-plugins-wp
description: Planeja, implementa e verifica migrações de plugins WordPress entre versões, incluindo APIs descontinuadas, PHP, dependências, contratos públicos e dados persistidos.
metadata:
  version: "1.0.1"
---

# Migração de plugins WordPress

1. Determine as versões de origem que podem atualizar diretamente, o alvo de WordPress/PHP, as dependências e os contratos que precisam continuar funcionando. Confira os metadados, a CI, o histórico e a documentação da versão-alvo. Trace as APIs alteradas até os pontos de entrada e consumidores reais.
2. Mapeie dados por escopo de site ou rede, versões de esquema, opções, metadados, tabelas, capacidades, tarefas agendadas e integrações. Defina pré-condições, ordem dos passos, invariantes que comprovam integridade e um plano de recuperação para cada alteração irreversível.
3. Implemente a migração no fluxo de atualização de instalações já ativas. Faça passos repetíveis, capazes de retomar após interrupção, e registre a versão concluída após validar seus efeitos. Considere execuções concorrentes e instalações grandes quando a operação puder ocorrer nessas condições. Use as APIs do WordPress e confira as limitações de `dbDelta()` quando aplicável.
4. Compare instalação limpa com atualização de cada origem suportada que tenha um caminho diferente. Use dados sintéticos representativos, cubra reexecução e interrupção segura e compare integridade e efeitos observáveis. Para multisite, verifique o escopo correto e sites com estados diferentes. Confirme contratos preservados e dependências na versão mínima declarada.
5. Entregue a matriz de caminhos verificados, os procedimentos de preparação, atualização e recuperação e as incompatibilidades remanescentes. Diferencie rollback de código de restauração de dados e indique quais passos foram ensaiados.

[Criação e atualização de tabelas](https://developer.wordpress.org/plugins/creating-tables-with-plugins/)

## Autoria e fontes

- Autoria original e manutenção sem declaração identificada na documentação disponível.
- O [padrão editorial](https://github.com/lbettero/padronizar-skills/tree/v1.0.1) orientou esta revisão, preparada com o Codex.
- Esta edição pública de portfólio parte da skill de HumanitasTech. Edição pública preparada com o Codex.
