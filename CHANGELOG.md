# Changelog

What changed in each version of Unified Mail. The newest is at the top; each release's notes on GitHub show the same list.

## Unreleased

## 0.3.3 (2026-12-02)

- Deleting or archiving several emails quickly no longer brings ones you just removed back into the list for a few seconds. An email you mark as unread no longer shows as read again for a moment.

## 0.3.2 (2026-11-18)

- Start minimized is now an option of its own in Settings → Startup, and applies every time Unified Mail starts, not only when it opens at sign-in.

## 0.3.1 (2026-11-18)

- Settings → Startup: Unified Mail can open when you sign in to your computer, so new mail notifies you from the start, and start minimized (on macOS, hidden in the Dock).

## 0.3.0 (2026-11-17)

- Conversations, as in Gmail: an email and the answers to it are now one row in the list, saying who wrote them and how many emails there are ("Anna, me 3"). Opening it shows the whole conversation, your own replies included: earlier emails as a line each (click one to read it), the newest and the unread ones in full. An answer you send appears in it, and so does one that arrives while you read.
- Archive, Delete and Move to Inbox act on the whole conversation, as in Gmail, and Undo puts it back as it was. Reply, Reply all and Forward at the end, and R, A and F, answer its last email; the arrow next to any email's date answers that one.
- The unread count on Inbox and on the app's icon counts conversations, as Gmail does.
- Windows: the app's icon in the taskbar is now as big as other apps' icons.

## 0.2.12 (2026-11-12)

- Pointing at a link in an email shows where it goes, at the bottom of the reader. A link whose text shows one site but goes to another, a common phishing trick, asks before it opens.
- Attachments show what they really are: invisible characters can no longer hide the end of a name (`Invoice.pdf…….html`), the icon follows the file's extension, and files that open in your browser or can run programs say so.
- When replies to an email would go to someone other than its sender, the reader says so, in orange when that's another site.

## 0.2.11 (2026-11-12)

- Removing an account no longer signs it out of Unified Mail on your other computers. To take back the app's access everywhere, use Third-party apps in your Google Account.
- When a folder or a search can't load, the list now says why, instead of “Inbox zero” or “Nothing matches”.
- Drafts started on your phone or in Gmail on the web are no longer deleted from Gmail when they look empty here, and what was written under the quote now shows. A reply draft opened while its email is open now saves and stays in its conversation, and changing From while a draft saves no longer leaves it unsaved.
- Undo after Send now always stops the email, also right after changing From. Replies and forwards no longer carry the original email's style rules, which could change or hide your own text for the recipient.
- While writing, typing after clicking Attach, a file's ✕ or ··· goes into your text instead of running shortcuts such as E (Archive). Holding E or Delete no longer archives or deletes a run of messages.
- A Delete that fails no longer puts the message in the Inbox. A sign-in Google stops accepting now shows Reconnect after the next sync, instead of errors for up to an hour. The Drafts folder no longer warns that a message couldn't be loaded while you type.
- macOS: an expired sign-in no longer asks for your keychain password again and again, and removing an account no longer asks for it.
- Windows: an email sent while an update downloads is no longer lost, and F5 or Ctrl+R no longer reload the window.

## 0.2.10 (2026-11-12)

## 0.2.9 (2026-11-12)

- macOS: updates you install from the app no longer ask for your keychain password. The signing in 0.2.6 was meant to do that but didn't. This update still asks one last time for each account: enter your password and click **Always Allow**.

## 0.2.8 (2026-11-12)

- Write emails: click the pencil above the message list, or press C. The new message opens where you read mail, from the account chosen in the sidebar (From picks another), and waits as a Draft at the top of the list while you read other mail. Click it to go back.
- Reply, Reply all and Forward: the buttons at the end of each email, the arrow and ⋮ next to its date, or R, A and F. You write your answer under the email, which stays whole above it, and its row shows a Draft tag until you send. Forwarding sends the email's files along; take off any you don't want.
- Attach files with Attach, up to 25 MB as in Gmail. Send with the button, or ⌘Enter on a Mac (Ctrl+Enter on Windows). For 8 seconds Undo brings the message back unsent, and if you quit the app meanwhile, it's sent right away. Discard has Undo too.
- The email you read now scrolls in one piece with its subject and sender, while Archive, Delete and the other buttons stay at the top. Space, Page Up and Page Down scroll it, also after you click into the email.
- A Sent folder shows the mail you've sent from all your accounts, with whom each email went to.
- Drafts are saved to each account's Gmail Drafts a moment after you stop typing ("Saved to Gmail"), so quitting the app doesn't lose them, and they're in Gmail on the web and your phone too. A Drafts folder lists them all, including drafts you started elsewhere: click one to go on writing. A reply's draft opens under its email.
- All Mail and search no longer list drafts, as in Gmail.

## 0.2.7 (2026-11-12)

- Search all your mail: click the magnifier above the message list, or press / (⌘F on a Mac, Ctrl+F on Windows). It searches every account at once with Gmail's own search, so words like from: and has:attachment work too, and marks the words you searched for. Click an account in the sidebar to see only its results.

## 0.2.6 (2026-11-11)

- macOS: updates no longer bring back the keychain password prompt or the question about your Downloads folder. Updating to this version asks one last time: enter your password and click **Always Allow** for each account, and click **Allow** the next time you save an attachment.

## 0.2.5 (2026-11-11)

- Messages without attachments, such as Steam's emails, no longer show a paperclip in the message list.
- While an attachment saves, a cross shows where its download arrow was, so you can see how much has arrived and cancel at the same time. Under the mouse the attachment turns red, and a click cancels. Save all works the same way.

## 0.2.4 (2026-11-11)

- The message list shows a paperclip next to the time of messages with attachments.
- While an attachment is saving, it shows how much has arrived, such as "1.2 of 3.4 MB", with a line filling up along its bottom. Under the mouse it says Cancel as before, and no longer changes width there.

## 0.2.3 (2026-11-11)

- Pictures carried inside an email, such as logos in signatures and screenshots pasted into the text, now show in place instead of as empty spaces, and no longer appear among its attachments.
- While an attachment is saving, click it again to cancel. A large attachment on a slow connection no longer fails to save after 30 seconds.
- The app's icon and name at the top of the sidebar are larger.
- macOS: the message's buttons (Archive, Delete, Mark as unread) and the window's red, yellow and green buttons now line up with the Inbox title, and the empty strip above the message is gone. The window still drags by the empty space between the message's buttons.
- macOS, dark mode: emails scroll with the trackpad and the mouse wheel again. Some, often ones with attachments, only scrolled by dragging the scroll bar.
- Dark mode: the email's scroll bar is dark like the message list's. On macOS you couldn't see where you were in a long email.

## 0.2.2 (2026-11-11)

- Messages show their attachments under the header. Click one to save it to your Downloads folder, or Save all for every file, then Show in Finder (Show in folder on Windows) to find it. Saved files are marked as coming from email, so your system checks them before they open. On macOS, the first save asks whether Unified Mail may use your Downloads folder.
- macOS: in full screen, the top of the sidebar no longer has an empty gap where the window buttons usually are. The Unified Mail name moves up into their place.

## 0.2.1 (2026-11-11)

- macOS: after an update, Unified Mail comes back under its own Dock icon. Before, it opened with a second icon next to it, and the icon you keep in the Dock looked closed. This starts with your next update after this one: updating to this version still shows the second icon one last time.

## 0.2.0 (2026-11-11)

- Drag the line between the message list and the message to make the list narrower or wider. The app remembers the width; double-click the line to reset it.
- A narrow window no longer squeezes the message: it stays at least 400 px wide, so a typical newsletter still fits, and the list narrows instead. The smallest window is a little wider than before (880 px).

## 0.1.14 (2026-11-10)

- macOS: after an update, the keychain password prompt comes up once per account instead of again and again, and no longer comes back every hour. Click **Always Allow** to stop it until the next update. Refusing it no longer makes the account look signed out.

## 0.1.13 (2026-11-10)

- macOS: new-mail notifications play a sound, as on Windows. You can turn it off in System Settings → Notifications → Unified Mail.
- macOS: links in emails open in your browser, and right-clicking in an email shows Open link, Copy link and Copy. Before, clicking a link did nothing, and the right-click menu's items didn't work. Keyboard shortcuts such as J, K and E also work after you click into an email.

## 0.1.12 (2026-11-10)

- macOS: the grey title bar is gone, so the app's name no longer shows twice. The window's buttons sit at the top of the sidebar, above the name. Drag the window by the sidebar's top, the list's header or the strip above the message. A click in the window while another app is in front now works right away, for example to drag the window or open a message.
- macOS: closing the window (the red button or Cmd+W) no longer quits Unified Mail. It keeps running in the Dock, so new mail still arrives and notifies you. Click the Dock icon to bring the window back; Cmd+Q quits.
- Windows: the grey Windows title bar is gone. The app's own icon and name at the top of the sidebar now head the window, and Minimize, Maximize and Close sit in its top-right corner. Drag the window by the sidebar's top, the list's header or the strip above the message.
- Pointing at a message in the list shows small Archive, Delete and Mark as read/unread buttons in place of its time, so you can act on it without opening it. In All Mail and Trash they offer Move to Inbox where the reader does.
- Unified Mail's data folder is now called `com.andeliseev.unified-mail`. Your accounts, settings and saved message lists move there by themselves the first time this version starts.

## 0.1.11 (2026-11-04)

- Keyboard shortcuts (J, K, E, #, Z, Shift+U, Shift+I) work with any keyboard layout, such as Russian, without switching to English first.
- The Delete button's tooltip names the Delete key instead of #. Both still delete.
- A new app icon: a white envelope on the blue tile. The website uses it too.
- When an account's sign-in expires, a **Reconnect** button appears above the message list (and in Settings). It opens Google's sign-in with that account already chosen, instead of an error after every sync that said to use Add account.

## 0.1.10 (2026-11-04)

- Dates are in English like the rest of the app ("Nov 4"), instead of in your system's language. Times keep your system's clock style: 24-hour or AM/PM.

## 0.1.9 (2026-11-04)

- In dark mode, emails are dark too, instead of a bright white block. Emails with their own dark design use it; others are darkened, keeping images and colored buttons. **Original** next to Archive / Delete shows an email in its original light colors.

## 0.1.8 (2026-11-04)

- A new app icon: the blue tile is the envelope, with its flap folded down. The website uses it too.

## 0.1.7 (2026-11-03)

- Wide emails fit the reading pane as soon as they open. Before, an email with a slow image could stay cut off, with a sideways scroll bar and links that didn't work, for 20 seconds or more.

## 0.1.6 (2026-11-03)

- Settings → Appearance: follow the system, or always light or dark.
- Opening Settings always checks for a new version, so one released while the app is open shows up there. The Update button is orange.

## 0.1.5 (2026-11-03)

- No changes in the app itself; only how releases are built.

## 0.1.4 (2026-11-03)

- The app updates itself: when a new version is out, Settings shows an **Update** button, and one click installs it, with no installer pages.

## 0.1.3 (2026-11-03)

- Wide emails, such as newsletters and receipts, are scaled down to fit instead of being cut off.
- Settings shows the app's version, with links to GitHub, the releases, the website and the privacy policy.

## 0.1.2 (2026-11-03)

- Notifications for new mail while the app is in the background; click one to open the message.
- The unread count shows on the taskbar / Dock icon.
- Mark as unread / read: a button in the reader, `Shift+U` / `Shift+I`, and the right-click menu.
- Right-click a message for its actions. The browser's own menu, in the system's language, is gone.
- Opening the app again brings its window forward instead of starting a second copy.

## 0.1.1 (2026-11-03)

- Fixed garbled text in some messages, when Gmail had already converted them to UTF-8.

## 0.1.0 (2026-11-03)

- First release: one inbox for all your Gmail accounts, plus All Mail and Trash. New mail appears within seconds. Archive, delete and move to Inbox, each with Undo. Older mail loads as you scroll, and there are keyboard shortcuts.
