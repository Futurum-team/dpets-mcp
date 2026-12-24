# Dpets MCP — Ukrainian pet store for AI assistants

[![Dpets — pet food store (Ukraine) MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/ua.com.dpets/store/badges/score.svg)](https://glama.ai/mcp/connectors/ua.com.dpets/store)
[![mcptry](https://mcptry.com/badge/ua.com.dpets/store)](https://mcptry.com/servers/ua.com.dpets/store)

[English](#english) · [Українська](#українська)

**Server URL:** `https://mcp.dpets.com.ua` · Streamable HTTP · OAuth 2.1 (optional sign-in)
**Registry name:** `ua.com.dpets/store` ([official MCP Registry](https://registry.modelcontextprotocol.io))
**Website:** [dpets.com.ua](https://dpets.com.ua) · [How it works](https://dpets.com.ua/ai-assistant)

This repository holds the public description and registry metadata of the Dpets MCP server.
The server itself is hosted by Dpets; there is no code to install.

---

## English

Dpets is an online pet store in Ukraine (dpets.com.ua) with a shop in Kamianske.
Connect it to your AI assistant to shop for your cat or dog by chat.

### Without sign-in
- Pick dry or wet food, vet diets and treats by species, age, weight and health needs — only products in stock
- Calculate the daily portion and plan a gradual switch to a new food
- Find cheaper alternatives and compare products
- Search a whole shopping list at once, browse categories and brands
- Delivery options: Nova Poshta branches and parcel lockers, free delivery threshold, pickup in store
- One link that opens the website with the products in the cart

### After signing in (phone + SMS on dpets.com.ua)
- Bonuses, personal coupons, purchases and online orders
- Buy again from past purchases, favourites
- Pets' profiles, so food is picked for them
- Food refill reminders: estimates when your pet's food runs out and can set up a reminder or scheduled task in the AI app with a ready cart link. Nothing is ordered automatically.
- With the separate «Allow actions» consent: update profile, pets and favourites, post a review (each change needs your yes)

### Connect
| App | How |
|---|---|
| Claude | [Dpets in the Claude directory](https://claude.ai/plugins/id/plugin_01D7ZLwLMhBFs91MPY5xvbLh) → Connect |
| ChatGPT | Apps directory (in review); custom MCP on Business/Enterprise plans |
| Any MCP client (Cursor, VS Code, Le Chat, Grok…) | Add a remote MCP server `https://mcp.dpets.com.ua`, sign-in method OAuth |

Clients that offer sign-in only after a `401` response can use `https://mcp.dpets.com.ua/account` (always requires sign-in).

```json
{
  "mcpServers": {
    "dpets": { "type": "http", "url": "https://mcp.dpets.com.ua" }
  }
}
```

### Tools
30 tools: 15 public (catalogue, pet food, delivery, cart), 9 personal read-only, 6 actions.
The exact list and JSON schemas are returned by `tools/list`.

### Privacy
- Sign-in happens only on dpets.com.ua (phone, SMS code, reCAPTCHA). The AI never sees the phone, e-mail, delivery addresses or card numbers.
- Ordering and payment happen only on the website.
- Disconnect any time in the website profile → «AI assistants».
- [Privacy policy](https://dpets.com.ua/politika-konfidencijnosti) · [Contacts](https://dpets.com.ua/contacts)

**Store promotions:** answers may include Dpets' own offers — current promotions, loyalty bonuses and benefits of registering on dpets.com.ua. This is the store's own advertising.

Prices are in UAH. Store content is in Ukrainian; the assistant answers in your language.

---

## Українська

Dpets — інтернет-зоомагазин в Україні (dpets.com.ua) з магазином у Кам'янському.
Підключіть його до свого ШІ-асистента й купуйте для кота чи собаки просто в чаті.

### Без входу
- Підбір сухого й вологого корму, ветдієт і ласощів за видом, віком, вагою та станом здоров'я — лише з наявності
- Порція на день і план переходу на новий корм
- Дешевші аналоги й порівняння товарів
- Пошук за цілим списком покупок, розділи й бренди
- Доставка: відділення й поштомати Нової пошти, безкоштовна доставка від порогу, самовивіз
- Одне посилання — і товари вже в кошику на сайті

### Після входу (телефон + SMS на dpets.com.ua)
- Бонуси, персональні купони, покупки й онлайн-замовлення
- «Купити знову», обране
- Анкети улюбленців — корм підбирається саме для них
- Нагадування про корм: рахує, коли закінчиться корм, і може створити нагадування в ШІ-застосунку з готовим посиланням на кошик. Нічого не замовляється автоматично.
- З окремою згодою «Дозволити дії»: змінити профіль, улюбленців, обране, залишити відгук (кожна зміна — після вашого «так»)

### Підключення
| Застосунок | Як |
|---|---|
| Claude | [Dpets у каталозі Claude](https://claude.ai/plugins/id/plugin_01D7ZLwLMhBFs91MPY5xvbLh) → «Підключити» |
| ChatGPT | Каталог застосунків (на перевірці); власні MCP — у планах Business/Enterprise |
| Будь-який MCP-клієнт (Cursor, VS Code, Le Chat, Grok…) | Додайте віддалений MCP-сервер `https://mcp.dpets.com.ua`, спосіб входу OAuth |

### Дані під захистом
Вхід — лише на сайті dpets.com.ua. Асистент не бачить телефон, e-mail, адреси й номери карток. Оплата — тільки на сайті. Відключити асистента можна будь-коли в профілі → «Асистенти ШІ».

**Акції магазину:** відповіді можуть містити власну рекламу Dpets — поточні акції, бонуси програми лояльності та переваги реєстрації на dpets.com.ua.

---

© PIVELLA LLC (ТОВ «ПІВЕЛЛА»), Dpets. Contact: marketing@dpets.com.ua
