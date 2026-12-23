# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> SOC Tools

<!-- film -->
![Ten seconds of SOC Tools: 22 tools do the monitoring, and the word beacon leaves two, each with its licence beside it](docs/about/flow.gif)

Tools for a security operations centre by job, each with its licence.

**[Open it](https://siteq8.github.io/soc-tools/)** | [How it works](https://siteq8.github.io/soc-tools/about/) | [بالعربية](#بالعربية)
<!-- /film -->

There are 48 of them, sorted by seven jobs. Each line says what the tool does, gives its licence and links to its code or its website, and says so in red when a project has stopped. It is one HTML page with a search box, and it needs nothing else.

## What is in it

| Job | Tools |
|---|---|
| Logs and SIEM | Wazuh, Elastic Stack, OpenSearch, Graylog, Kibana, Logstash, Sigma, AlienVault OSSIM, Prelude SIEM, Apache Metron |
| Endpoints | Velociraptor, osquery, Sysmon, GRR Rapid Response |
| Intrusion detection | Suricata, Snort, Zeek, Security Onion, Falco, OSSEC, pfSense |
| Cases and automation | TheHive, Cortex, Shuffle, StackStorm, Tracecat, n8n |
| Threat intelligence | MISP, OpenCTI, Yeti, YARA, RITA, AC-Hunter, GOSINT, OpenDXL |
| Forensics | Wireshark, Arkime, Malcolm, Stenographer, Zui, Timesketch, Plaso, FAME, Cuckoo Sandbox |
| Monitoring | Prometheus, Grafana, Fluentd, PRADS |

Some tools do more than one job. Choosing a job shows all of them, so Velociraptor comes up under Endpoints and under Forensics.

Most of the list is open source, but not all of it. Graylog, Security Onion and n8n publish their code under licences with limits on commercial use. Sysmon is free from Microsoft, AC-Hunter is a commercial product with a free edition, and TheHive has been commercial since version 5.

Some projects on the list have stopped, and the line of each one says so: AlienVault OSSIM, Prelude SIEM, Apache Metron, GOSINT, Stenographer and Cuckoo Sandbox.

## Change the list

Open [docs/index.html](docs/index.html) and copy a row of the table:

```html
<tr data-job="ids monitoring" data-words="packets PCAP">
  <th scope="row">Name<small>Intrusion detection, monitoring</small></th>
  <td>What it does, in one sentence.</td>
  <td>Licence</td>
  <td><a href="https://github.com/…">GitHub</a></td>
</tr>
```

- `data-job` holds the jobs the tool does: `siem`, `endpoints`, `ids`, `soar`, `intel`, `forensics` or `monitoring`.
- `data-words` holds other words people may search for. They are not shown.
- A sentence inside `<em>` is printed in red. Use it when a project has stopped, or changed its name or its owner.

The numbers beside the jobs are counted by the page.

## Limits

- A place on the list is not a recommendation. The tools were not tested against one another.
- The list was last checked in December 2026. Projects stop and change their licences, so look at the project's own page before you build on it.

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

My textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), explains what a security operations team does and leaves the names of the tools to this list. When a project stops or changes its licence I correct the list, and the chapter stays right.

SOC Tools is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
أدوات مركز العمليات الأمنية مرتبة بحسب المهمة، مع رخصة كل واحدة.

**[افتحها](https://siteq8.github.io/soc-tools/)** | [شرحها](https://siteq8.github.io/soc-tools/about/ar/)
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

يشرح كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) عمل فريق العمليات الأمنية ولا يسمي أدواته، أما الأسماء ففي هذه القائمة، فإذا توقف مشروع أو تغيرت رخصته عدلت القائمة وبقي الفصل صحيحا.

&rlm;SOC Tools من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT for this page, see [LICENSE](LICENSE). Each tool has a licence of its own.
