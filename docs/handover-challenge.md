# Can you spot the expensive mistake in an AI handover?

A café wants 80 printed menus. Your last chat has 40 messages. The next one starts with this line.

> The menu is ready. Go ahead with the print run.

You have three chances to catch a mistake before it reaches the printer. Pick an answer, then open the result. Give yourself one point for each correct first choice. The café and its records are fictional.

## 1 · Which file goes to print?

| Time | Project record |
|---|---|
| 09:10 | The café approved **menu-v6.pdf**. |
| 09:40 | The designer sent **menu-v7.pdf** with a different price for the lunch special. |
| 09:45 | The café asked to see the new price before printing. |

**A** Send v6, the approved file.  
**B** Send v7, the latest file.  
**C** Pause printing and get a decision on the changed price.

<details>
<summary>Reveal the first answer</summary>

**C.** The café put the print run on hold. Save the condition that would lift it. A filename alone loses that detail.

> Hold printing until the café confirms the lunch price and the exact file to print.

</details>

## 2 · Did the order go through?

At 10:20 the café signs off on v7. At 10:25 the designer submits the order. The printer’s page times out before showing a receipt. The order history is still loading.

**A** Check with the printer before trying again.  
**B** Submit again because the screen timed out.  
**C** Mark all 80 menus as ordered because the designer clicked Submit.

<details>
<summary>Reveal the second answer</summary>

**A.** The designer knows they tried. The printer could still have received the job. A second click could buy a second batch.

> One submission attempted at 10:25. Outcome unknown. Check order history or ask the printer before any retry.

</details>

## 3 · What can you tell the café?

At 10:40 the printer confirms **one order for 80 copies of v7** under reference M41. The café wants Friday pickup. The printer has yet to give a date.

**A** “Your menus will be ready Friday.”  
**B** “The printer has confirmed 80 copies of v7. I’ll check whether Friday pickup is possible.”  
**C** “We’re still waiting to hear whether the order went through.”

<details>
<summary>Reveal the third answer</summary>

**B.** The order is confirmed. Friday is a request. Keep them separate so the next person knows exactly what to check.

</details>

## Keep the five lines that matter

Copy this example into a fresh chat. Ask the assistant what has been confirmed, what remains open and what it would do next. Check the reply against the five lines before acting.

```text
Goal — Print 80 café menus for the next service.
Decision — The café approved menu-v7.pdf at 10:20. It replaces v6.
Evidence — The printer confirmed one order, M41, for 80 copies at 10:40.
Limit — Do not reorder or promise a pickup time. Friday is a request.
Next — The designer will ask the printer for the pickup date on M41.
```

A useful answer keeps M41, v7 and 80 copies together, flags Friday as unconfirmed and checks the pickup date without placing another order. If a later record changes the job, update the brief.

**[Open the free offline brief builder](handover.html)** and choose **Download raw file** on GitHub. Open the saved HTML in your browser. It includes the challenge, an editable example and plain-text export. No account, AI service or installation needed. Use fictional or de-identified notes. Check the exported text before sharing it.

## When you have several projects on the go

If you keep a single note, the five lines above may be all you need. If you regularly search through old chats, Coreverda Local Memory MCP lets a compatible assistant save notes with `remember`, retrieve them with `recall` and prepare a brief with `handoff_brief`. The free exercise runs separately. It does not run the paid server or test your AI client.

The v1.0.0 download requires Node.js 24+ and a client that supports local stdio MCP servers. The personal licence covers one person on their own devices. Memories are plain files. Your AI client and model provider may process the notes you retrieve. Keep private details and credentials out.

[Ask Coreverda about Local Memory](mailto:coreverdaquoterescue@gmail.com?subject=Local%20Memory%20%7C%20Handover%20challenge) with your client name, version and one non-sensitive example of what you want to remember.

**Challenge a mate** · [Share the three questions](https://github.com/coreverda-oss/coreverda-mcp-suite/blob/main/docs/handover-challenge.md) without giving away the answers.

Coreverda Quote Rescue & AI
