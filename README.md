<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="SOC Tools">
  </picture>
</p>
<!-- /logo -->

# SOC Tools

A list of 48 tools for a security operations team, sorted by the job they do. Each line says what the tool does, gives its licence and links to its code or its website. It is one HTML page with a search box, and it needs nothing else.

Open it at **https://siteq8.github.io/soc-tools/**

![The list, with the drawers for each job on the left](docs/about/shot-en.webp)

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

Some tools do more than one job. The drawer for a job shows all of them, so Velociraptor is under Endpoints and under Forensics.

Most of the list is open source, but not all of it. Graylog, Security Onion and n8n publish their code under licences with limits on commercial use. Sysmon is free from Microsoft, AC-Hunter is a commercial product with a free edition, and TheHive has been commercial since version 5.

Some projects on the list have stopped, and the line of each one says so: AlienVault OSSIM, Prelude SIEM, Apache Metron, GOSINT, Stenographer and Cuckoo Sandbox.

## Change the list

Open [docs/index.html](docs/index.html) and copy a row of the table:

```html
<tr data-job="ids monitoring" data-words="packets PCAP"><th scope="row">Name<small>Intrusion detection, monitoring</small></th><td>What it does, in one sentence.</td><td>Licence</td><td><a href="https://github.com/…">GitHub</a></td></tr>
```

- `data-job` holds the drawers the tool belongs to: `siem`, `endpoints`, `ids`, `soar`, `intel`, `forensics` or `monitoring`.
- `data-words` holds other words people may search for. They are not shown.
- A sentence inside `<em>` is printed in orange. Use it when a project has stopped, or changed its name or its owner.

The numbers on the drawers are counted by the page.

## Limits

- A place on the list is not a recommendation. The tools were not tested against one another.
- The list was last checked in December 2026. Projects stop and change their licences, so look at the project's own page before you build on it.

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

SOC Tools is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). The chapters explain the job and leave the names to this list. When a project stops or changes its licence the list is corrected, and the chapter stays right. It adds:

- The tools a security operations centre runs on, from collecting logs to automating the response (chapter 19, Security Operations, Threat Intelligence and Incident Response)
- Tools for an investigation, from capturing packets to building the timeline (chapter 19, Security Operations, Threat Intelligence and Incident Response)
- Enough free tools for a newcomer to set up a lab at home (chapter 21, People, Culture and Workforce)

The [About page](https://siteq8.github.io/soc-tools/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

قائمة من 48 أداة يحتاج إليها فريق العمليات الأمنية، مرتبة بحسب المهمة التي تؤديها، ومع كل أداة رخصتها ورابط شيفرتها أو موقعها.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

تشرح فصول الكتاب عمل الفريق ولا تسمي الأدوات، أما الأسماء ففي هذه القائمة، فإذا توقف مشروع أو تغيرت رخصته عدلت القائمة وبقي الفصل صحيحا.

- الأدوات التي يقوم عليها مركز العمليات الأمنية، من جمع السجلات إلى أتمتة الاستجابة (الفصل 14، مراقبة الأمن والعمليات الأمنية)
- أدوات التحقيق الرقمي، من التقاط الحزم إلى بناء الخط الزمني (الفصل 15، الاستجابة للحوادث والتحقيق الرقمي)
- ما يكفي المبتدئ من الأدوات المجانية ليبني مختبره في البيت (الفصل 19، المسيرة المهنية في أمن المعلومات)

في [صفحة عن الأداة](https://siteq8.github.io/soc-tools/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT for this page, see [LICENSE](LICENSE). Each tool has a licence of its own.
