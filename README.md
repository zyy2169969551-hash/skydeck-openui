# 🔥 SkyDeck — Burn the forecast chat

**Live demo:** https://zyy2169969551-hash.github.io/skydeck-openui/
**60-second auto demo:** https://zyy2169969551-hash.github.io/skydeck-openui/?demo=1

Weather apps and chatbots both make you read. SkyDeck answers with an **interface**.

Type a city (or tap one) and SkyDeck fetches live weather from Open-Meteo, generates an **OpenUI Lang** program, and streams it into the OpenUI `Renderer` — hero, metric tiles, bar charts, day rows and interactive checklists appear as the program arrives. Buttons inside the generated UI fire `onAction`, which generates the next screen. No chat thread, no paragraphs, no API key.

## Screens (all generated, all tappable)
- 🌤️ **Today** — hero, feels-like / wind / humidity, 24h temperature chart, verdict
- 🏃 **Best run window** — hourly run score from temperature, rain and wind
- 🧥 **What to wear** — outfit checklist computed from conditions
- 📅 **7-day plan** — daily highs chart + forecast rows + best day
- 🎒 **Packing list** — computed from the week's extremes and rain risk

## How OpenUI is used
- Component library defined with `defineComponent` + Zod schemas (`Hero`, `Metric`, `Bars`, `Day`, `Card`, `Btn`, `Check`, `Note`, `Row`, `Stack`)
- `createLibrary({ root: "Stack", components })` + `<Renderer library response isStreaming onAction />` from `@openuidev/react-lang`
- The right-hand panel shows the exact OpenUI Lang program streaming in, so judges can watch UI being generated
- `Btn` uses `useTriggerAction()` — tapping generated UI generates the next screen

## Run it
It's one static file. Open `index.html` via any static server, or use the live demo above. Weather data: [Open-Meteo](https://open-meteo.com) (free, no key). UI: [OpenUI](https://www.openui.com).

Built by LinRui Xu (@kale_zyy) for the [Burn The Chat](https://www.burnthechat.com) OpenUI Buildathon — Application track.
