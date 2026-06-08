# Níveis de Ameaça

## Introdução

O sistema de níveis de ameaça do Observatório Nacional de Segurança Cibernética é uma ferramenta essencial para avaliar e comunicar o estado atual das ameaças cibernéticas no Brasil. Ele permite que indivíduos e organizações ajustem suas medidas de segurança de acordo com o nível de risco, proporcionando proteção robusta e informada.

---

## Níveis de Ameaça

### 🟢 Verde — Baixo

**Descrição:**
Indica um baixo risco de atividade cibernética maliciosa. São recomendadas medidas preventivas de rotina para manter sistemas e redes seguros.

**Medidas Recomendadas:**
- Manutenção regular de software e sistemas.
- Atualização constante de antivírus e outras ferramentas de segurança.
- Conscientização básica sobre práticas seguras na internet.

---

### 🔵 Azul — Prontidão

**Descrição:**
Sinaliza um risco geral de aumento nas atividades de hacking ou vírus. Requer a identificação de sistemas vulneráveis e a implementação de contramedidas.

**Medidas Recomendadas:**
- Auditorias de segurança em sistemas críticos.
- Implementação de patches e atualizações de segurança.
- Treinamento de funcionários sobre novos tipos de ameaças.

---

### 🟡 Amarelo — Elevado

**Descrição:**
Indica um risco significativo devido ao aumento da atividade maliciosa. Exige monitoramento constante e implementação imediata de contramedidas.

**Medidas Recomendadas:**
- Monitoramento contínuo de redes e sistemas.
- Implementação de firewalls e sistemas de detecção de intrusões (IDS).
- Preparação de planos de resposta a incidentes.

---

### 🟠 Laranja — Alto

**Descrição:**
Denota um alto risco de danos ou interrupções severas. Exige monitoramento de segurança mais rigoroso e pode incluir o isolamento de redes menos críticas.

**Medidas Recomendadas:**
- Isolamento de redes não críticas.
- Aumento da frequência de backups e testes de recuperação.
- Reforço de políticas de acesso e autenticação.

---

### 🔴 Vermelho — Severo

**Descrição:**
Indica um risco severo com interrupções generalizadas ou comprometimentos significativos. Requer a desativação de conexões e o uso de métodos de comunicação alternativos.

**Medidas Recomendadas:**
- Desativação de conexões não essenciais.
- Uso de comunicações alternativas seguras.
- Implementação de protocolos de emergência e resposta rápida.

---

## Metodologia de Cálculo dos Níveis

Os níveis de ameaça são calculados com base em análise contínua de múltiplas fontes de dados, combinando logs de DNS nacionais com inteligência cibernética de plataformas especializadas.

### Logs de DNS

Os logs de DNS nacionais fornecem uma visão abrangente das atividades de rede em território brasileiro, permitindo a identificação de padrões de tráfego suspeitos, anomalias e picos de consultas a domínios maliciosos conhecidos.

---

### Fontes de Inteligência Cibernética

#### [Talos — Cisco](https://talosintelligence.com)
Vasta base de dados sobre ameaças cibernéticas globais. Utilizado para identificar novas ameaças, vulnerabilidades e reputação de IPs e domínios.

#### [Radar — Cloudflare](https://radar.cloudflare.com)
Monitora o tráfego global de internet em tempo real, fornecendo insights sobre ataques DDoS, padrões de tráfego suspeitos e tendências de DNS.

#### [Cybermap — Kaspersky](https://cybermap.kaspersky.com)
Visualiza ataques cibernéticos em tempo real, destacando regiões mais afetadas e os tipos de ataques predominantes.

#### [Threat Intelligence — Palo Alto Networks (Unit 42)](https://unit42.paloaltonetworks.com)
Relatórios e feeds de ameaças avançadas produzidos pela equipe de pesquisa Unit 42, com foco em campanhas de malware, APTs e exploits.

#### [X-Force Exchange — IBM](https://exchange.xforce.ibmcloud.com)
Plataforma colaborativa de inteligência de ameaças com dados sobre IPs maliciosos, URLs, hashes de malware e vulnerabilidades.

#### [AbuseIPDB](https://www.abuseipdb.com)
Base de dados colaborativa de IPs reportados por abuso, útil para identificar origens de ataques e varreduras maliciosas.

#### [URLhaus — abuse.ch](https://urlhaus.abuse.ch)
Banco de dados público de URLs utilizadas para distribuição de malware, mantido pela comunidade de segurança.

#### [PhishTank](https://www.phishtank.com)
Repositório colaborativo de URLs de phishing verificadas, amplamente utilizado como fonte de bloqueio em soluções DNS e proxies.

#### [OpenPhish](https://openphish.com)
Feed automatizado de URLs de phishing identificadas por análise própria, com atualizações frequentes.

#### [Shodan](https://www.shodan.io)
Motor de busca para dispositivos expostos na internet. Utilizado para identificar ativos vulneráveis no território nacional.

#### [GreyNoise](https://www.greynoise.io)
Classifica e filtra ruído de internet — varreduras massivas, bots e scanners — permitindo focar em ameaças reais e direcionadas.

#### [AlienVault OTX — AT&T Cybersecurity](https://otx.alienvault.com)
Plataforma open-source de inteligência de ameaças com pulsos de dados colaborativos sobre IOCs (Indicadores de Comprometimento).

---

## Conclusão

O sistema de níveis de ameaça do On-Sec.Org é essencial para manter a segurança digital no Brasil. A combinação de logs de DNS nacionais com múltiplas fontes de inteligência cibernética garante uma avaliação precisa e oportuna, ajudando a proteger indivíduos e organizações contra riscos emergentes.

---

Para mais informações ou para relatar qualquer incidente, entre em contato através do e-mail [contato@on-sec.org](mailto:contato@on-sec.org).