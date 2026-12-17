<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:12002f,50:6d28d9,100:ec4899&text=Geet&fontSize=96&fontColor=ffffff&fontAlignY=36&desc=Music%20is%20better%20together&descSize=20&descAlignY=58" width="100%" alt="Geet: music is better together" />

<a href="https://listengeet.com"><img src="https://img.shields.io/badge/Listen_now-listengeet.com-ec4899?style=for-the-badge" alt="Listen now" /></a>
<a href="https://github.com/listengeet/geet"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github" alt="Source code" /></a>
<a href="https://reddit.com/r/listengeet"><img src="https://img.shields.io/badge/Community-r%2Flistengeet-ff4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Reddit community" /></a>

<br />

**An open source music app for the web and Android, licensed AGPL-3.0.**<br />
Play it, save it, share the moment.

</div>

<br />

<table>
<tr>
<td width="33%" valign="top">

### 🎧 Jams
Listen with friends, in sync.

</td>
<td width="33%" valign="top">

### 💬 Friends and chat
Talk about the song while it plays.

</td>
<td width="33%" valign="top">

### ✨ AI assistant
Ask for music from the Geet catalog.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 📥 Offline
Keep listening without a connection.

</td>
<td width="33%" valign="top">

### 🎶 Playlists
Build your own collections.

</td>
<td width="33%" valign="top">

### 👀 Guest mode
Preview for about 40 seconds, no sign-in.

</td>
</tr>
</table>

## Under the hood

<div align="center">

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs" alt="Next.js" />
<img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo" alt="Expo" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk" alt="Clerk" />
<img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
<img src="https://img.shields.io/badge/Backblaze_B2-E21E29?style=flat-square&logo=backblaze" alt="Backblaze B2" />
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel" alt="Vercel" />
<img src="https://img.shields.io/badge/NVIDIA_NIM-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA NIM" />

</div>

```mermaid
flowchart LR
    U([Web and Android]) --> A[API<br/>api.listengeet.com]
    U --> M[Media Worker<br/>media.listengeet.com]
    A --> D[(Supabase Postgres)]
    M --> S[(Audio storage)]
```

## Build it with us

Geet was never about making money. Found a bug or have an idea? [Open an issue](https://github.com/listengeet/geet/issues/new/choose) or send a pull request. Start with the [contributing guide](https://github.com/listengeet/.github/blob/HEAD/CONTRIBUTING.md) and [code of conduct](https://github.com/listengeet/.github/blob/HEAD/CODE_OF_CONDUCT.md).

<div align="center">

**If you like Geet, [star the repo](https://github.com/listengeet/geet) ⭐**

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:12002f,50:6d28d9,100:ec4899" width="100%" alt="" />

</div>
