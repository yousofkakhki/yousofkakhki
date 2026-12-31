# Yousef Kakhki

**Senior Backend Engineer & Technical Lead** · Tehran, Iran

I build backend systems for payments and live media. A question I often start with is what the system should do when a dependency stops responding.

[Portfolio](https://kakhki.me/en) · [Résumé](https://kakhki.me/files/yousef-kakhki-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/yousefkakhki/) · [Email](mailto:me@kakhki.me)

## Payment Recovery Lab

[Run the TypeScript and PostgreSQL demo](https://github.com/yousofkakhki/payment-recovery-lab) to see what happens when a payment provider records a charge but its reply never arrives. The simulator lets you retry the request and recover the original receipt. The 12 integration tests include 24 concurrent submissions with the same key and a worker failure after the provider commits.

## Engineering decisions

| Project | Decision | Tools |
| --- | --- | --- |
| [Payment gateway](https://kakhki.me/en/projects/crypto-fiat-payment-gateway) | I saved each payment intent before contacting a provider. Retries could reuse that record, and operators could reconcile delayed replies. | Node.js, REST |
| [Live classroom](https://kakhki.me/en/projects/honar-amoozesh-live-classroom) | I reserved two-way connections for teachers and approved speakers. Viewers watched the lesson with a short delay. | WebRTC, HLS, NGINX |
| [Investment analytics](https://kakhki.me/en/projects/investment-analytics-platform) | I moved portfolio calculations into backend services and exposed partial or stale results through the API. | TypeScript, Node.js |
| [Interactive hologram](https://kakhki.me/en/projects/ai-hologram-realtime-backend) | I led the integration of pose estimation and projection control. The renderer could hold the display steady if the camera feed dropped. | Python, FastAPI, WebSocket |

At Capitalino I led a four-person software and AI team. Our hologram installation won **Best Booth at ITEX 2024**.

## Recent work

At Damirat Steel, I built [four publishing and market reporting workflows](https://kakhki.me/en/projects/damirat-steel-n8n-automation) with n8n and PostgreSQL. I also adapted a [Codex workspace for the team](https://kakhki.me/en/projects/damirat-steel-codex-workspace). In [my Persian-language fork](https://github.com/yousofkakhki/codex-mobile-persian), Persian messages read right to left while code and file paths stay left to right.

I’m interested in senior backend engineering and hands-on technical leadership, including remote work and employer-supported relocation to Germany, the Netherlands or Canada.
