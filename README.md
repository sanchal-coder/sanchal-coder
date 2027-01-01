<h1 align="center">Hi 👋, I'm Sanchal Ghosh</h1>

<p align="center">
  <b>Full stack engineer. Backend at heart.</b><br/>
  I like React, but I <i>trust</i> Postgres.
</p>

<p align="center">
  <img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExbjJwYXFqMXVxZnBoNHo2dHN4bHJ6enIwaHQxbmRmdjEwcmI3cnowNCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/mcsPU3SkKrYDdW3aAU/giphy.gif" width="400" alt="Animated GIF" />
</p>

```ruby
class Sanchal < ApplicationRecord
  has_many   :side_projects, dependent: :probably_unfinished
  has_many   :open_source_forks
  belongs_to :the_backend, optional: false

  validates :works_on_my_machine, presence: true
  validates :works_in_production, presence: true # the hard one

  def currently_learning
    ["system design", "AWS", "advanced Rails patterns", "making slow things fast"]
  end

  def center_a_div
    raise NotImplementedError, "have you considered an API endpoint instead?"
  end
end
```

## 🧪 Things I've built

**[liveKitAgent](https://github.com/sanchal-coder/liveKitAgent)**: an AI voice receptionist for a salon. When she doesn't know something, she asks her supervisor instead of confidently making it up. More of us should try it.<br/>
<sub>Python · LiveKit · FastAPI · Pinecone · Firebase</sub>

**[selfOrgSys](https://github.com/sanchal-coder/selfOrgSys)**: throw messy text at it and it works out whether that's an incident, an issue, a task or just a note, and how worried to be. Runs on plain rules with zero LLMs, which is practically vintage now. **[Try it →](https://self-org-sys.vercel.app)**<br/>
<sub>Next.js · React · Supabase</sub>

**[punchGame](https://github.com/sanchal-coder/punchGame)**: a punching bag in your browser. You can put a photo on it. Cheaper than therapy, faster than a retro. **[Throw hands →](https://sanchal-coder.github.io/punchGame/)**<br/>
<sub>One HTML file. No framework was harmed.</sub>

## 🌍 Open source side quests

- **[Archive of Our Own](https://github.com/otwcode/otwarchive)**: my contribution to one of the internet's great libraries was [deleting a mailer nobody used](https://github.com/otwcode/otwarchive/pull/5558). The best code is no code.
- **[KubeAid](https://github.com/Obmondo/KubeAid)**: [architecture diagrams and docs](https://github.com/Obmondo/KubeAid/pull/483), because Kubernetes is easier to fear when you can see it.
- **[React Kolkata](https://github.com/reactplay/react-kolkata)**: [footer links](https://github.com/reactplay/react-kolkata/pull/16) for the community site. Yes, frontend. We all have a past.

## 🛠 The toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=ruby,rails,react,js,ts,postgres,docker,redis,linux,git,aws" alt="Ruby, Rails, React, JavaScript, TypeScript, PostgreSQL, Docker, Redis, Linux, Git, AWS" />
</p>

<details>
<summary><b>📊 Obligatory GitHub stats</b> (click if you enjoy numbers without context)</summary>
<br/>
<p align="center">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api?username=sanchal-coder&show_icons=true&theme=tokyonight" alt="GitHub stats" />
</p>
<p align="center">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=sanchal-coder&layout=compact&theme=tokyonight" alt="Most used languages" />
</p>
<p align="center">
  <img src="https://github-contributor-stats.vercel.app/api?username=sanchal-coder&limit=5&theme=tokyonight&combine_all_yearly_contributions=true" alt="Top contributions" />
</p>
</details>

## 🤝 Say hi

Got a gnarly backend problem, a Rails opinion, or a strong feeling about database indexes? My inbox returns `200 OK`.

<p align="center">
  <a href="https://www.linkedin.com/in/sanchalg/">
    <img src="https://img.shields.io/badge/LinkedIn-blue?logo=linkedin&style=for-the-badge" alt="LinkedIn" />
  </a>
  <a href="mailto:sanchal.ghosh.1@gmail.com">
    <img src="https://img.shields.io/badge/Email-red?logo=gmail&style=for-the-badge" alt="Email" />
  </a>
</p>
