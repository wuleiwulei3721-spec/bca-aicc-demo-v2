# BANK 1 AICC Demo V2 - Current Status

Last updated: 2026-11-03 +08:00

## 1. Overall Status

The project is a mature front-end demo for BANK 1 AICC. It includes authentication, global shell, agent status and call toolbar, inbound voice workspace, HaloBCA, Webchat, and WhatsApp customer simulations, video demo, live chat workspace, static Monitoring screenshots, call management configuration, Social Media Interaction Log, routing configuration, local-only employee management, and a local-only design system page. Visible management pages now open as closable workspace tabs so agents can switch back to active call, popup, and Live Chat tabs.

This repository is still a demo application:

- Most data is mock data; Common Phrase, Common Number, and Common Link use FastAPI + independent local MySQL for local development and non-persistent in-browser fallbacks for customer builds. The old Node + SQLite implementation is retained only as Common Phrase legacy rollback code.
- Most state is local Zustand state.
- There is no production backend integration. Common Phrase, Common Number, and Common Link FastAPI/MySQL modes are local-only; customer builds default to demo data without external services.
- There is no real voice/video/chat gateway integration.

## 2. Completed Foundation

- Vite React TypeScript project.
- Ant Design integration.
- Less token system.
- Ant Design theme file.
- React Router route protection.
- Zustand stores.
- Base components.
- Admin CRUD components.
- Vercel SPA rewrite.
- GitHub remote configured.

## 3. Completed Authentication

- `/login` page.
- Demo login validation.
- Session storage.
- Public login guard.
- Authenticated layout guard.
- Logout confirmation.
- Active service guard blocking logout.

## 4. Completed Global Shell

- BANK 1 branded header.
- Collapsible side menu.
- Menu search in expanded side menu.
- Customer-visible Monitoring menu with exactly three static entries in order: `Home-Agent`, `Home-TL SPV`, and `Monitor-RTFM OM`, mapped to the three supplied screenshots in order. Runtime source changes were limited to `src/mock/monitoring.ts`; menu, workspace, and store reuse its constants without edits. Source code and architecture have not changed since the successful lint/build checks. No API or permissions were added.
- Customer-visible `AI` side-menu group with `Quality Manage` and `AI Assist Config` external links; both open a new browser tab without changing the current workspace.
- Route-aware menu selection.
- Left-menu management entries open or reuse workspace page tabs instead of replacing the workbench.
- Registered management-page URLs remain compatible by opening the matching workspace tab and returning to `/`.
- Unified customer/local visibility profile for local-only menus and guarded routes.
- Header notification button.
- Header Internal Chat entry.
- Agent profile area.
- Header uses separate brand, call-toolbar, and right-action regions; profile name and team/status text truncate within compact fixed widths.
- A global `OperationFeedbackProvider` now renders the latest non-blocking operation result once, centered below the Header for four seconds. It covers transfer, CRM/ticket, Email, Call Management, Routing Config, and local Employee Management outcomes; contextual validation, warning, confirmation, and approval dialogs retain their original roles.
- Single-action Sign In; the former service-mode selector is removed from the profile menu and header.
- Profile menu follows explicit Unsigned / Not Ready / Ready / Pre-AUX / AUX state branches, with current status displayed beside the team name.
- Status after Sign-in is shared Global Control Configuration, defaults to Not Ready, and applies to the next sign-in in the current browser session.
- Global Control `System Idle Log-out Timeout` is a single-select field with values from `15` to `240` minutes in 15-minute increments; `30` minutes remains the default. `Auto Log-out Warning Lead Time` accepts `0` to suppress the advance warning, or a value less than the selected timeout; automatic log-out still occurs at the selected timeout.
- Global Control `Digital Media Capacity` configures active service capacity through `Max Digital Media Services` (default 3) and Live Chat Current ended-session retention through `Max Live Chat Ended Session Retention` (default 10).
- Header Log Out first blocks active call or Live Chat services; when no service is active, it blocks signed-in Ready and Pre-AUX states until the agent switches to Not Ready or AUX. Unsigned, Not Ready, and AUX states then use a confirmation dialog.
- Idle system log-out monitors Unsigned, Not Ready, and AUX states, resets on window activity or warning dismissal, optionally shows a pre-expiry warning when configured, and returns to Login at the selected timeout.
- Sign out confirmation and active-service block.
- AUX reason menu from AUX Reason Management.
- All Not Ready states expose AUX Reason options; if a customer service remains active during After Call Work, choosing one displays Pre-AUX while the saved Global Control countdown continues and then automatically enters AUX.
- Agent Settings entry separated at the bottom of the profile menu with system prompt sound on/off control.

## 5. Completed Agent and Call Toolbar

- Agent status model: Unsigned, Ready, Not Ready, AUX, Pre-AUX.
- The current demo account retains fixed full-channel capability internally; no service mode is exposed to the agent and no legacy service-mode mismatch prompt is shown.
- Call statuses: Idle, Incoming, Talking, Hold.
- Answer, Hold, Transfer, Hang Up. During video calls, Hold and Transfer remain visible but are disabled.
- Hang Up uses a split-button only when its current media has an active abnormal end reason; otherwise it remains the normal single Hang Up action.
- The toolbar restores the Ready / Not Ready button. Default Not Ready sign-in can enter Ready once, then keeps Ready visible but locked until a Voice or Video Incoming popup occurs; thereafter it supports normal two-way toggling for that signed-in session. Default Ready sign-in is immediately toggleable.
- Voice/video After Call Work remains Not Ready until its configured automatic Ready transition. When the agent chooses AUX during the call or ACW while another service remains active, the header profile retains Pre-AUX through ACW while the toolbar timer displays Not Ready, then the state automatically enters AUX without restarting the saved countdown.
- Timer display.
- Global Control `Auto Cancel ACW Duration` drives the next voice/video After Call Work timer.
- Toolbar More menu currently exposes Outbound Call; toolbar display settings are hidden from the More menu.
- Customer-number Outbound Call and Customer Information phone outbound retain `Miss Information` or `Financial Risk` as the per-call reason. Ordinary Agents retain the TL approval request and approval result popup; TL-and-above accounts call directly. The external outbound AUX is required when placing a call, not when submitting its approval request. A pending ordinary-Agent approval starts its 10-second countdown only after the TL popup renders and shows additional pending-request count when queued; on timeout the popup closes and the agent receives `Approval timed out. Please submit the outbound call request again.` Completed number calls enter `Talking` without creating or activating an `Outbound Call` workspace tab. The Call Number form uses aligned controls.
- `Outbound Call > Call Agent` shows only SPV and TL entries for every role. Calling an agent does not require an outbound AUX, enters `Talking` without creating an `Outbound Call` workspace tab, and keeps the current workspace selected.
- Call identification and Skill display during call lifecycle; both outbound call types display `Skill -`.
- An Agent may use only the most recently approved, unused outbound request; a later approved request invalidates earlier unused approvals and requires a new application for those calls.
- Active-call and not-ready handoff warnings.

## 6. Completed Workspace Tabs

- Home tab.
- Home tab defaults to `Home-Agent` (`home-agent`); selecting `Home-TL SPV` (`home-tl-spv`) switches the screenshot in the same Home tab.
- Home is the only top workspace tab that keeps an icon; other top workspace tabs are text-first.
- `Monitoring > Monitor-RTFM OM` (`monitor-rtfm-om`) opens or reuses the existing closable Monitor tab and displays the third supplied screenshot, retaining its bottom-right `AI Assistant Fail SLA` popup as static content.
- HaloBCA Demo tab.
- Webchat Demo tab.
- WhatsApp Demo tab.
- Customer and local profiles expose the Email workspace entry below WhatsApp.
- Customer and local profiles expose the Social Media workspace entry immediately below Email.
- Customer profiles expose a separate `Social Media > Interaction Log` workspace-page entry.
- Fixed Live Chat tab.
- Dynamic PSTN / Voice Call tabs; outbound number and agent calls remain toolbar-only interactions without a workspace tab.
- Dynamic Video Call tabs.
- Closable workspace page tabs for visible Call Management, Routing Config, local-only Employee Management, and local-only Design System pages.
- Closable workspace page tab for the visible Social Media Interaction Log page.
- Duplicate management page tabs are prevented by stable `page:*` tab keys.
- Ended call tab close behavior.
- A new voice/video interaction automatically removes all ended voice/video tabs and their embedded CRM workspaces, leaving only the latest call available for CRM editing.
- Active call tab close protection.
- Live Chat unread, duration, and unanswered SLA alert display.

## 7. Completed Inbound Voice Workspace

- Shared `InteractionWorkspace` layout.
- PSTN call simulation.
- HaloBCA voice workspace.
- Shared Customer Information keeps the compact name-plus-icon/value presentation. The shared customer-context column containing Customer Information, Customer Journey, Ticketing History, Next Best Action, and Quick Action is fixed at `270px` on desktop across inbound voice/video, Live Chat, Email, and Social Media workspaces; narrow stacked layouts may expand it to the container width. Identified profiles show country-coded Phone, contact verification suffix on Email, CRM Customer Number, and CRM Segmentation, with Special Handling inline at the end of the Segmentation row; every customer without a valid CRM CIS shows `Unidentified Customer`, keeps the three icon rows with `-` placeholders except for a channel-provided WhatsApp number in an unidentified WhatsApp Phone row, hides Segmentation / Special Handling, and exposes no CRM-dependent or customer-phone outbound actions. The toolbar may still use the anonymous caller or channel-side Guest context for call identification. The shared access duration is fixed mock data in `mm:ss` or `hh:mm:ss`, separate from Email SLA and Social Media reply-SLA timers.
- KBV-approved CRM CIS customer-information refresh demo: no manual Customer ID entry; valid same-origin CRM postMessage responses refresh profile, journey, and ticket history while retaining `Verified`.
- Customer Information card.
- CRM-identified Customer Information cards include a compact `Special Handling` action and an `All Contact Details` viewer; both are available after identity recognition, independent of verification status. The viewer includes HaloBCA and defaults Phone / Email to the identified customer profile when structured CRM contacts are absent. Both entries are hidden before identity refresh and for Guests.
- Customer Information verification is channel- and media-aware: PSTN, HaloBCA Voice/Video, and Webchat Voice/Video show the verification status with compact `KBV`; logged-in HaloBCA text shows the status with compact `PIN`; WhatsApp, Email, Webchat text, Social Media, and HaloBCA text guest hide both the status and action. Social Media's populated customer state is `Identified, Unverified`. WhatsApp uses the CRM WhatsApp contact as the displayed Phone value when available.
- Guest customer information is identity-aware: channel-side Guest status is retained for routing/context, but the shared card shows `Unidentified Customer` with `-` placeholders for Email / Customer Number and for Phone except when an unidentified WhatsApp interaction supplies its channel phone number; Segmentation / Special Handling remain hidden until a valid CRM CIS identifies the customer.
- Customer Verification V2 right-side tab for KBV.
- KBV V2 captures HaloBCA Voice login status from the first handoff. All HaloBCA rules expose `Same for Both` / `Logged In` / `Not Logged In` in management; Perbankan and Kartu Kredit use HaloBCA-only logged-in 3-answer rules plus multi-channel Phone/HaloBCA-not-logged-in 5- and 4-answer rules respectively, while other skills retain one `Same for Both` configuration. Rule rows support Copy and prevent overlapping enabled conditions.
- Call Flow Detail modal: PSTN displays IVR Journey only; HaloBCA Voice / Video and digital channels display the customer-selected Business Menu Selection Record instead. The HaloBCA demo defaults to `Credit Card`. Transfer History is always shown and includes the current agent's active service row with `-` duration / transfer time until completed.
- Send Email modal.
- CRM-backed read-only customer contact display with an `IdcardOutlined` `All Contact Details` header viewer. The Customer Number / CIS row uses a centered `SIC` marker in the shared icon slot. Its grouped left-channel/right-value list supports multi-value and empty CRM states while reusing the legacy editor's channel icons. Legacy Contact Management DEMO is local-only and disabled by default.
- Two Demo login identities: `888888 / 888888` is Agent Budi Kartika (`EMP-10027`) and `666666 / 666666` is TL Maya Santoso (`EMP-10108`). Both use the same workbench and the shared no-photo agent avatar rule; TL receives `transfer:external-number`, which displays `Transfer Number` with consultation-first transfer and conference actions. Ordinary Agent Call Agent lists are limited to SPV and TL records; TL sees all records. Outbound number and Customer Information phone actions use the active outbound AUX gate; ordinary Agents retain TL approval requests and approval result popups, while TL calls directly. Both outbound call types keep the current workspace focused instead of activating a customer screen pop, and their toolbar Skill value is `-`.
- Customer Journey: Phone, HaloBCA, Webchat, WhatsApp, Email, and Social Media history. Phone, HaloBCA, Webchat, and WhatsApp rows derive the displayed value from the Category of every Ticket in the linked Interaction Log record, show `-` when no Ticket exists, omit success/failure icons, and reuse its media-specific read-only detail modal; Email and Social Media retain the existing Interaction Detail modal. Unidentified customers receive no customer-specific journey data and display `No data available.`.
- Ticketing History displays one-line-ellipsized Ticket Category, CRM Ticket ID, and created date; Ticket Category is also used as the dynamic CRM tab title. Unidentified customers receive no customer-specific ticket data and display `No data available.`.
- Shared CRM Ticket modal for inbound voice, video, and digital workspaces: it uses the Transfer / Outbound dialog component and is positioned at the right side of the workspace. The compact `Ticket` header retains the light-blue title treatment, rounded modal frame, and standard right-side close. Its one white content surface matches the Customer Information outbound-reason modal. Product / Category / Summary / Note labels are bold; One-Click Generation remains normal weight. Category and Product are searchable single-select dropdowns, with Product disabled before Category and filtered by the supplied Category-Product mapping; long selected values use the standard fixed-height one-line ellipsis, with the arrow right-aligned and vertically centered. All four control values use 12px primary text and an 18px line height. Summary has a visible 250-character limit and Note has a 1000-character limit; both counts are normal-weight 11px text inside the lower-right of the editor. The white form body scrolls independently while One-Click Generation stays at the left of the fixed footer and Cancel / Confirm stay on the right. All four fields are required. Each opening and One-Click Generation prepares an editable valid mock draft. Confirm saves an in-memory CRM ticket, clears the open form for the next ticket, and adds it to Ticketing History.
- Next Best Action displays configured recommendations when available and `No data available.` when no customer-specific recommendation is available.
- Quick Action uses globally configured enabled actions in persistent display order across call, Email, and Social Media workspaces; clicking refreshes or opens the local CRM mock detail tab with the configured Link Address as its reference.
- Dynamic CRM business tabs.
- CRM screenshot with fallback.
- Assistant screenshot with fallback.
- Common Links tab.
- Verification tab for side-by-side CRM comparison.
- Call Transfer modal includes Transfer IVR targets from Common Number.
- Voice Transfer supports Ready-only agent filtering, Agent-only SPV/TL transfer-target visibility, SPV/TL priority ordering, consultation cancellation for agent and number targets, a compact Actions column, release transfer for skill / IVR, consultation-first number transfer with retryable deterministic failure, and conference mode that temporarily disables toolbar Transfer.
- Active PSTN voice shows `IVR: +08123456789`; outbound number and agent calls show a `+`-prefixed target; HaloBCA voice/video shows the logged-in customer phone with `+` or `HaloBCA: 0000000000000000` for guests.
- Transfer success/failure uses an English banner below the toolbar. The local-only `Channel Simulation > Transferred Call` preview shows `Transferred from Maya Lestari.` on the receiving seat for four seconds, plus a green transfer icon after the channel duration without consuming customer-card action space.

## 8. Completed Video Call Workspace

- Video Call workspace using the shared interaction layout.
- HaloBCA video customer profile.
- OpenEye floating client overlay.
- OpenEye screenshot rendering.
- HaloBCA video desktop sharing is customer-initiated from the BCA-owned HaloBCA client screenshot.
- Agent-side video floating window only views the customer-shared screen.
- Video calls keep toolbar Hold and Transfer visible as disabled actions.
- Hang Up hides OpenEye overlay and resets share state.

## 9. Completed Live Chat Workspace

- Formal `Live Chat` tab uses the `LiveChat2Page` implementation.
- The retired pre-`LiveChat2Page` implementation and its dedicated customer-list / conversation components have been removed. Live Chat customer bubbles use the fixed customer icon; agent avatars across the workbench and Interaction Log details use the first display-name character rather than photographs.
- Current / History customer list. Current unifies active service sessions up to the Global Control `Max Digital Media Services` limit (default 3) and recently ended Live Chat sessions up to `Max Live Chat Ended Session Retention` (default 10) for continued CRM editing; Close or the next retention-capacity eviction moves an ended session to History.
- Unified WhatsApp / HaloBCA / Webchat customer list; channel filter controls are hidden for the three-channel demo.
- Customer panel collapse / expand.
- Access-time and message-time sorting.
- Star color state remains for compatibility, but the customer list star marker UI is hidden.
- Unread clearing on focus.
- SLA / unanswered state with a horizontal unanswered progress bar in expanded and collapsed customer list states.
- Live Chat workspace tab aggregates unanswered warning and breach customer counts with compact colored badges.
- Conversation workspace.
- Conversation header keeps only the total service duration; unanswered reminder timing remains in the customer list.
- Current WhatsApp, HaloBCA, and Webchat conversations show `AI Assistant` turns with a centered one-paragraph bot summary; History excludes the summary. Newly simulated text handoffs show a per-session summary-loading state for about 1.5 seconds before the prepared demo summary appears.
- Send message local state.
- End Service retains the completed session in Current without counting it as active service; Close moves it to History while keeping existing CRM behavior.
- Ended Current cards show a compact, unframed, light-gray text label (`Agent`, `Customer`, or `Timeout`) right-aligned on the customer-name row; a tooltip retains the full wording while the Customer Information card remains unchanged.
- Ended conversations show the full reason (`Agent ended`, `Customer ended`, or `Timed out`) immediately left of the header `Close` action.
- New Live Chat handoffs stop at the configured `Max Digital Media Services` limit and remain in the customer-side simulated queue when capacity is full.
- End Service uses a split-button only when DM has an active abnormal end reason; otherwise it remains the normal confirmation-based End Service action.
- Customer-ended mock session handling.
- Transfer modal from voice and conversation workspaces; ordinary Agents see only SPV and TL transfer targets, while TL and other roles see all targets.
- Live Chat transfer supports release transfer only; its Transfer Agent list does not expose a three-party Conference action.
- Quick Replies right-side tab, with local My Phrases maintenance using 50-character Shortcut Code and 2000-character Quick Reply limits.
- Public Phrases in Quick Replies are read-only from the shared local Common Phrase API; only `Active` entries are shown, while `Disabled` entries remain available in management.
- Agent replies are blocked before sending when they match Call Management sensitive words.
- Message Record right-side tab with complete selected-range message context in ascending time order, including intermediate Conversation messages without skipping.
- Message Record Search applies the edited date range and keyword, auto-locates the first keyword occurrence, and shows right-aligned `current/total`, Previous match, and Next match controls below the conditions. Totals count keyword occurrences rather than matching messages; only the current occurrence is orange and all other occurrences are yellow. Navigation stops at the first and last occurrence without wrapping, disables at `0/0`, and empty-keyword searches show the selected-range context with `0/0` disabled.
- Message Record limits the inclusive exact-second date range to 168 hours, accepts shorter ranges, validates both the picker and Search, and defaults from the latest current-session message backward 168 hours. Draft changes apply only after Search; new messages retain applied conditions and location, while session-ID changes reset them.
- Message Record keeps the date range, keyword, and Search controls on one compact row; result navigation is below and right-aligned. Message rows do not show hover, focus, or selection backgrounds, and the panel does not show a static Max 7 days helper. The shell and global state are unchanged.

## 10. Completed HaloBCA Demo

- Customer-side HaloBCA stage.
- Voice / Video / Live Chat channel selection.
- Registered / Guest customer type.
- V1.8 HaloBCA flow screenshots extracted from the customer requirements document for channel, guest input, queue, connected, PIN, sharing, and satisfaction states.
- Customer-side text pages are presented as BCA-owned read-only screenshots; Netinfo behavior is shown as SDK/API handoff and agent workspace handling.
- Service closed screenshot.
- Voice handoff to Agent Workspace.
- Video handoff to Agent Workspace.
- Live Chat handoff to Live Chat workspace.
- Registered HaloBCA text / Live Chat supports one agent-initiated PIN request per session, with immediate disablement and no disabled-button hint. Active sessions can initiate independently; success or failure updates the card, and the failure-status hint remains.
- The single customer demo client returns results only for the currently connected HaloBCA customer. Older active sessions can still initiate but may remain `Verifying` without a result.
- Voice client screenshots retain keypad capability for IVR transfer scenarios.

## 11. Completed WhatsApp Demo

- Customer-side WhatsApp simulation.
- Chat request screenshot.
- Business selection screenshot.
- Agent chat screenshot.
- Live Chat handoff.
- Satisfaction rating screenshot.
- Reuses HaloBCA demo framework with WhatsApp-specific steps.

## 12. Completed Webchat Demo

- Customer-side Webchat simulation is available from Channel Simulation below HaloBCA.
- Current scope is text only; voice and video media are not yet implemented.
- Webchat supports Guest customers only; the Demo no longer exposes a Registered customer option.
- Guest customers show contact information / business selection before queue.
- Webchat handoff opens Live Chat with a new Webchat customer session.
- Webchat customer cards retain the internal `Webchat` channel value for routing but display `bca.co.id` as the customer-facing access channel label.
- Webchat PIN verification is temporarily hidden pending customer confirmation.
- Webchat queue, agent chat, and satisfaction rating use the latest desensitized screenshots from the customer Webchat folder.

## 13. Implemented Email Workspace

- `Channel Simulation > Email` is available in both customer and local visibility profiles.
- Email opens or reuses one closable Email workspace tab; closing it falls back to Home.
- High-density desktop workspace for mailbox folders, shared customer context, `CRM / Email` content, and the thread record rail inside Email.
- Inbox, Sent, Drafts, and Trash folder switching with search, refresh feedback, counts, selected mail, read state, and SLA progress.
- Reply, normal new email, built-in response templates, basic rich-text controls, Save Draft, autosave, and Send. Email Forward and Transfer operations are removed from Inbox, Sent, compose state, and alternate draft paths; historical transferred status presentation remains supported where useful.
- Sending a Reply or normal draft adds a Sent record and related thread item; replying marks the source email replied and stops its SLA.
- Drafts can be opened and edited; Trash has a recover flow back to Inbox.
- Ignore supports AD, Spam, and Sales Email reasons, moves the email to Trash, and stops its SLA.
- Customer context directly reuses the shared Customer Information, Journey, Ticketing, NBA, and Quick Action column; Customer Information shows Email as the access channel.
- The workspace directly reuses Live Chat's `CrmPanel`: CRM uses the same screenshot and Email replaces the visible Conversation label while keeping the same tab styling.
- The shared customer context column is fixed at 270px in the Email layout. The Customer Information access duration uses the fixed value from the email mock profile; the mailbox SLA timer remains dynamic and separate. Mailbox folders use solid green, blue, orange, and red icon circles with a subtle active background; search uses one prefixed input plus a separate refresh control.
- Ticket modal reuses the shared CRM Ticket component: Category and Product use searchable single-select dropdowns, Product is filtered by Category, Summary and Note are editable required fields, and One-Click Generation creates an editable valid mock draft from the left of the fixed footer. Summary is limited to 250 characters, Note to 1000, and both show a normal-weight 11px lower-right in-input count. Confirm clears the retained right-side modal after local CRM save. Email and interaction workspaces share the same below-toolbar success notice, and Email no longer renders a separate Ticket saved status badge. The internal CWU mock stores the selected Category and Product as single values.
- Email verification is hidden because Email verification rules are not confirmed.
- Ticket Summary and Note now reuse the shared limited-input component; management Remark fields use the same count treatment with a 2000-character default.
- All Email workflow state is front-end local state and resets after refresh or closing/reopening the tab.
- Email Record Inquiry and Email Template Deploy are not implemented in this scope.

## 14. Implemented Social Media Workspace

- `Channel Simulation > Social Media` is available in both customer and local visibility profiles, directly below Email.
- Social Media opens or reuses one closable workspace tab; closing it falls back to Home.
- The standalone agent workspace provides search, channel, item-type and status filters, reply SLA progress, a queue for Chats / Comments / Mentions / Reviews, CRM preview, post detail, and local CWU prototype states. Current lists In Progress items and History lists Monitoring and Closed items. The shared Customer Information card uses the populated `Identified, Unverified` mock state, hides verification status / action, and shows a fixed `mm:ss` or `hh:mm:ss` access duration independent of the reply SLA timer.
- Review items include a local draft and Send reply interaction. Queue, filters, drafts, replies, CWU, and active selection reset after refresh or closing/reopening the tab.
- Demo data covers Facebook, Instagram, X, YouTube, LinkedIn, TikTok, App Store, and Google Play using anonymized mock content.
- The separate `Social Media > Interaction Log` page is customer-visible. It uses anonymized mock records for Twitter, Facebook, Instagram, YouTube, TikTok, and LinkedIn; supports channel, message type, customer account, agent, team, BCA account, ticket type, mandatory customer-contact time range, distribution time, first-response time, response-duration, and summary filters; exposes agent lookup; and provides alert and conversation detail modals.
- Social Media Interaction Log applies current front-end role scoping: OM, RTFM, SPV, and TL can view all seeded records; ordinary agents see only records assigned to their session display name.
- The Social Media workspace and Social Media Interaction Log do not add real social API delivery, authentication, moderation, persistence, routing, or service-ending behavior.

## 15. Completed Call Management

Customer-visible pages:

- Verification Rules, implemented as Verification Rule V2.
- Global Control Configuration.
- Blacklist.
- Priority List.
- Common Phrase.
- Common Link.
- Attachment Management.
- Quick Action Management.
- Common Number.
- Sensitive Word.
- AUX Reason Management.
- Abnormal End Reasons.
- The Call Management menu label, workspace top tab, and page heading are all Voice/Video/Chat Interaction Log.
- Login Log.

These pages open from the left menu as closable workspace tabs. Direct `/call-management/*` visits open the matching workspace tab and return to `/`, preserving active interaction tabs. Call Management timestamps use `DD-MM-YYYY HH:MM:SS`.

Implemented behaviors:

- Verification Rule V2 CRUD.
- Verification Rule V2 Question Bank with a 100-character Question Name limit and shared count style.
- Rule preview using agent verification modal.
- Scenario-based KBV question model.
- Verification Rules Channel options are dynamically derived from active channel/media configuration: the default data produces `Phone`, `HaloBCA Voice`, `HaloBCA Video`, `Webchat Voice`, and `Webchat Video`; existing rule rows remain unchanged, unavailable rule values remain readable as inactive, and only HaloBCA Voice / Video expose HaloBCA Login Status.
- Verification Rules uses `Customize Group` for the custom-group label and generated names, preserving existing custom names.
- Mandatory Correct is disabled and derived from the selected question count; every Mandatory question must be correct.
- Verification blocks normalize to Mandatory > Dynamic > Static > Alternative > Customize Group regardless of addition order, preserving question order and relative custom-group order.
- Blacklist required single-channel batch add with a Status switch defaulting to Enabled, shared `62` Phone / WhatsApp country code and phone-number mode, Phone-only selectable restriction policies, fixed WhatsApp and non-phone `Prohibit Transfer to Agent` policy, a Country Code list column (`-` for non-phone channels), duplicate preview/skip, inline enabled/disabled list Status switch, status filtering, 2000-character Reason, and delete. Seeded Created By values use `1234-Admin`.
- Priority list add / batch add / delete with required 2000-character Reason, single-channel query and batch-add selectors, shared Phone / WhatsApp Country Code (`62` default) / Phone Number mode, Country Code list column, duplicate validation that excludes Match Rule, and seeded Created By values shown as `1234-Admin`.
- Priority Match Rule filtering.
- Common Phrase local full-stack closure: the React API contract is now compatible with a FastAPI + local MySQL target path and a native TypeScript Node + SQLite rollback baseline. Both cover Demo-owned fields, validation, duplicate conflicts, category/phrase CRUD, status changes, batch move, cascade delete, sorting, Remark, and create/update audit metadata.
- Common Phrase runtime modes: local development defaults to FastAPI + MySQL; `VITE_COMMON_PHRASE_MODE=demo` selects in-browser mock data for published/static customer builds, and the retained Node + SQLite code is legacy rollback only. Customer management actions reset after refresh in demo mode.
- Common Number local full-stack closure: FastAPI + local MySQL persists Common Number CRUD, server-side Name / Number / Status queries, trim-plus-lowercase uniqueness for Name and Number, 2000-character Remark, and Updated Time / Updated By metadata. `0002_common_number` is a new Alembic migration and does not modify the applied Common Phrase migration.
- Common Number runtime modes: local development defaults to `VITE_COMMON_NUMBER_MODE=api`; published/static customer builds default to independent bundled demo data. The Common Number management page and call Transfer IVR read the same configured store, and Transfer IVR requests Active entries only.
- Common Link local full-stack closure: FastAPI + local MySQL persists Common Link CRUD, server-side Website Name / Website URL queries, trim-plus-lowercase uniqueness for both values, HTTP(S) URL validation, 2000-character Remark, and Updated Time / Updated By metadata. `0003_common_link` is a new Alembic migration and does not modify the applied Common Phrase or Common Number migrations.
- Common Link runtime modes: local development defaults to `VITE_COMMON_LINK_MODE=api`; published/static customer builds default to independent bundled mock data. The Common Link management page and agent workspace Common Links tab read the same configured store; static demo-mode management changes reset after refresh.
- Common Phrase, Common Number, and Common Link no longer display runtime-mode banners or demo-session deletion wording. Business-facing error/retry feedback remains; local API persistence and static demo-mode behavior are unchanged.
- Common Phrase management displays only Shortcut Code, Common Phrase, Category, Updated Time, Updated By, and Actions; query controls are Shortcut Code and Common Phrase alongside the category panel. Backend status filtering and other model fields remain available internally and do not imply additional list columns.
- Common Phrase Add/Edit forms show Shortcut Code, Category, and Common Phrase only. Existing hidden Remark/Status values are preserved during edits; new entries retain the internal empty Remark and Active defaults. The restored list no longer forces a 1400px horizontal scroll.
- Common phrase batch move between categories.
- Common Phrase Management: Add/Edit forms and query result lists omit Remark. Existing remark values remain compatible and are preserved when editing other phrase fields.
- Public phrase linkage into the Live Chat Quick Replies tab reads the same API and filters to `Active`.
- `npm run check:local` provides a fast read-only API and SQLite integrity check; `npm run db:inspect` prints the local schema and Common Phrase records.
- Local FastAPI environment is installed and verified on this machine: Python 3.12.10, MySQL 8.0.46, independent `aicc_demo_local`, backend virtual environment, dependencies, Alembic migration, `/docs`, API health, FastAPI tests, and `npm run check:fastapi` all pass.
- FastAPI browser verification covered login, Common Phrase create/edit, refresh persistence, Active/Disabled public-phrase filtering, re-enabling a phrase, and Live Chat Public Phrases. The temporary acceptance phrase was deleted after the test; the MySQL seed data remains unchanged.
- Common Link CRUD for 200-character Website Name / HTTP(S) Website URL fields, 2000-character Remark, Updated Time, and Updated By; the list places update time before update person at the end.
- Common Link feeds the shared right-side Common Links tab in voice, video, and Live Chat workspaces from the same local API or static demo data source.
- Quick Action Management CRUD for 200-character Action Name / Link Address fields, Status, Remark, display order, and Updated By / Updated Time metadata. Existing seeded rows remain administrator-owned mock data; new or edited rows use the current operator. The compact customer-context Quick Action card reads enabled entries in configured order across call, Email, and Social Media workspaces without navigating externally.
- Common number CRUD for IVR transfer target name, number, status, 2000-character remark, Updated Time, and Updated By; the list places update time before update person at the end.
- Enabled common numbers feed the call Transfer modal `Transfer IVR` tab.
- Sensitive word CRUD with a 100-character Sensitive Word field, fixed category dictionary, 2000-character remark, Updated Time, and Updated By list metadata.
- Sensitive word detection in Live Chat agent reply sending.
- AUX Reason Management Productivity Type (`Productive` / `Non-Productive`) filtering and editing, plus a read-only list `Support Outbound` status maintained by a switch in the edit modal. Remark uses the shared 2000-character limit. Updated Time includes seconds and new edits use the current operator. `Callback Finrisk` and `Callback Misinform` are the active default customer-outbound AUX reasons; disabled reasons cannot be selected for outbound permission.
- Abnormal End Reasons CRUD for configurable Voice, Video, and DM service end reasons, seeded with two disabled DM reasons only; remark, Updated Time, and Updated By use the shared management standards.
- Abnormal End Reasons filters by Keyword, Applicable Media, and Status.
- Interaction Log for current-agent Phone, HaloBCA Voice, HaloBCA Video, HaloBCA DM, Webchat, and WhatsApp records, seeded with 30 mock records.
- Interaction Log filters by keyword, channel, media type, call scenario, call type, ended by, rating score, and date range, defaulting to the current day.
- Interaction Log list separates Customer Name / Customer ID and Agent Name / Agent ID, shows Contact, Call Scenario, Call Type, Queue, Service Time, Ended By, Rating Score, and QM Score.
- Numeric QM Scores open a read-only third-party QM system-window preview at the source image ratio; only the source image's top-right X closes it, and empty scores render as non-interactive `-`.
- Interaction Log Rating Score is `1` to `5` or `-`; PSTN is not interaction-bound to its periodic satisfaction outreach and renders `-`, while HaloBCA, Webchat, and WhatsApp mock records include stored ratings with optional feedback.
- Interaction Log details use a consistent layout: Voice and Video show left media playback, middle transcript, and a read-only Ticket / Summary card plus Satisfaction panel on the right; DM shows conversation bubbles plus the same right-side panels without an empty media column. Each Ticket uses a CRM-style ID label and one plain Category text value styled like Summary; Product is retained but not displayed. Ticket entries and the single AI-generated service Summary are separated inside one scrollable card. Satisfaction shows stars and the final rating number without a denominator.
- Interaction Log treats CWU summary as mandatory and read-only in the query page, so Summary Status, Summary Time, and edit actions are not exposed.
- Interaction Log uses `Contact` for the customer-side identifier: phone and WhatsApp numbers, BankID for logged-in HaloBCA/Webchat, and guest IDs for guest Webchat.
- Email and Social Media records are intentionally excluded from `Call Management > Voice/Video/Chat Interaction Log`; Social Media records are shown only in the separate `Social Media > Interaction Log` page.
- Login Log records successful system Login plus manual and idle Log Out events in current demo memory. It defaults to the last seven calendar days, includes 19 seeded records across that period, and sorts Time descending. It filters combined Employee ID / Name keyword, Time Range, Operation, and Log Out Type; Login renders `-`, while manual and idle Log Out render `User` and `System` respectively.
- Local store state for demo changes.

### Attachment Management delivery

- Three-level sample categories use an initially expanded standard Tree with independent selection/expansion and inline child insertion; tables and management editor category options show complete slash-separated paths. Email and Live Chat picker Category controls use a shared 32px expandable TreeSelect with nested folder-name titles, an initially expanded sample hierarchy, full-path search and selected labels, single-category subtree filtering, and clear to All Categories. Email checkbox and Live Chat radio selection remain unchanged.

- Implemented the customer/local authenticated `/call-management/attachments` workspace tab after Common Link, shared admin filters/table, hierarchical category CRUD with child creation, up to five levels (root depth 1), unique sibling names, recursive folder deletion with a concise single-sentence warning without counts and confirmed atomic removal of all descendant categories and library entries, subtree selection, upload, Download without Preview, Edit with optional file replacement, confirmed Delete, and update audit metadata.
- Shared memory-only catalog/content registry supplies valid safe BANK 1 PDF, image, and MP4 sample bytes. Name now always derives from the original uploaded filename including extension; the independent Name input and 200-character cap are removed, and compatibility input `name` is ignored in favor of `fileName`. Category/Remark edits retain content IDs; replacement updates filename/Name, keeps the entry ID stable, creates a new content ID, blocks stale pending references, and preserves historical sent references and their original names/bytes until full refresh.
- The approved quick attachment UI cleanup reuses the extracted `AdminCategoryPanel` in both Attachment Management and Common Phrase with the existing classes/styles and per-page deletion policies; Common Phrase categories remain flat. It removes the attachment management subtitle and standalone category modal/dropdown, places the existing read-only generated ID first, keeps Name single-line, and uses shared 32px form controls, a small Switch with an Enabled label, status badges, primary Plus Add, 24px icon buttons, a file button with hidden native input and one filename display, and adaptive decimal B/KB/MB sizes. This is UI cleanup; Email, Live Chat, and binary lifecycle limits remain unchanged.
- Email inline/popup composers and customer Send Email retain the original layout: library selection opens only through the pre-existing `Template Config > Attachment` native `Choose File` field, with original entry visibility, icon/filename rows, and `tinyRemoveX` for adjusting multiple files. The independent attachments area, extra Add Attachments button, size counter/bar, and layout overrides are removed; no attachment field is added elsewhere. Customer locked/read-only popups have only template-derived attachments when the original upload entry is hidden. Template/manual source ownership, deduplication, draft restoration, and sent snapshots remain. Oversized combinations can be staged and saved/autosaved; Send revalidates all references and the 10 MB total mock MIME limit. Mandatory templates, read-only body, locked receiver, and customer-card close-only Send behavior remain intact.
- HaloBCA, Webchat, and WhatsApp agent chat share session-isolated staged attachments and atomic text/file Send validation. Pending/pre-Send attachment lists offer metadata and Remove only, with no Preview or Download. Sent `AttachmentMessage` displays static image thumbnails, filenames, and sizes without click preview or download; Conversation/Message Record filename search remains. Failed sends retain text, file, and quote; ended/history conversations are read-only.
- Fixed draft-ID autosave picker closure using stable mode/source/thread identity and customer Email overlay layering with local picker/preview layers and scrolling body/fixed Send toolbar.
- Email and Live Chat library pickers show all enabled attachments without channel format or size filtering and allow their selection. Both pickers offer Download without Preview; existing final Send format/size validity rules and the library upload limit of 20 MB remain unchanged.
- All attachment data resets on full refresh; no attachment backend, runtime switch, SMTP, gateway, or production permission integration was added.

## 16. Completed Routing Config

Routing Config is visible by default.

Pages implemented:

- VDN.
- Access Sites.
- Channels.
- Business Types.
- Skill Queues.
- Site Access Volume.
- Skill Routing Rules.
- Working Time Plans.

These pages open from the left menu as closable workspace tabs. Direct `/routing-config/*` visits open the matching workspace tab and return to `/` while preserving feature-flag redirects.

Implemented behaviors:

- Admin-style query toolbars.
- Add / Edit / View / Delete modal patterns where applicable.
- Status badge display.
- Channel media business config.
- Routing Config media type options include Voice, Video, DM, and Non-DM.
- Instagram, LinkedIn, Facebook, X, Tik Tok, and YouTube support DM plus Non-DM; Email, AppStore, and PlayStore support Non-DM only.
- Channels Edit Channel media type selector shows all configured media types, while selected values drive the Business Config tabs.
- Media types without available Business Config fields show the standard no-configuration information prompt.
- DM channel Business Config includes Queue Configuration for outside-service-hours, queue waiting (with `{queuePosition}`), queue auto-reply when a queued customer sends a message, long-wait threshold/message, and queue timeout threshold/message. Voice follows the Phone Voice no-configuration prompt; non-Phone Video keeps its existing queue configuration without the DM-only auto-reply and long-wait fields.
- DM and Non-DM Business Config both support selecting and previewing a fixed new-customer alert sound; the selected sound plays once on a new matching interaction when System prompt sound is enabled.
- Voice and Video Business Config do not show an alert-sound configuration and continue to use OpenEye ringing.
- Channels Business Config Agent Service warning and breach threshold labels include colored status dots that reuse Live Chat SLA warning and breach colors.
- Phone account management disabled. Account list and Add/Edit forms omit Credential / Secret Ref.
- Business Types `Source Business Code`.
- Skill Queues include required `Access Code` after `VDN` in list columns and Add / Edit / View forms; Keyword search includes Access Code. Derived Channel / Media values reverse-look up Skill Routing Rules that target each queue and aggregate multiple values. Optional `SL (%)`, `AHT Target` (seconds), and `QM Target` (percentage) can be configured and displayed per queue. The `Agents` list column and `Assigned Agents` field in Add / Edit / View forms are removed; internal assigned agent counts and their existing values on edit/save are preserved.
- Skill Routing Rules batch behavior and duplicate handling.
- Working Time Plans hide internal plan IDs from query, list, editor, and preview surfaces.
- Working Time Plans show Holiday Schedule as closed all day with editable dates and names, fixed disabled 00:00–23:59 times, and unchanged working-hour behavior for the other schedules.
- Local store state for demo changes.

## 17. Completed Local-Only Employee Management

Employee Management is implemented in `main` but is visible only when `VITE_APP_VISIBILITY_PROFILE=local`; customer/default profile hides the menu and redirects direct routes. In local profile, the page opens as a closable workspace tab.

Implemented page:

- Employee Profile.

Implemented behaviors:

- Admin-style query toolbar with Employee ID, Employee Name, AICC ID, Organization Unit, Position Type, Employee Status, and Employee Role filters.
- Add / Edit employee profile modal with English UI fields and optional Alias field.
- Employee profile table with status badges and row actions.
- Password Reset action is displayed as a placeholder button with no click effect.
- Agent Capacity Settings modal with Skill Configuration and Other Configuration tabs.
- Skill Configuration selects Routing Config Skill Queues first, then stores Agent Weight / Skill Weight for selected skills per employee.
- Other Configuration stores Live Chat Max Services per employee.
- Local mock store state for demo changes, seeded with 11 employee profiles including the `1234 / Admin` system-administrator record corresponding to existing `1234-Admin` audit labels. Admin is an employee-profile role only; it adds no login account, authorization, or CTI identity.
- Employee Profile now normalizes legacy `EMP-` IDs to numeric strings when loading/saving local profiles; newly generated IDs and manual input use digits only, preserving leading zeroes. Login/session internal identifiers remain compatible. Shared audit writes use numeric ID-name labels; the three local full-stack lists also normalize legacy audit labels for display. `1234-Admin` stays unchanged, and historical MySQL values are not rewritten.

## 18. Completed Design System

`/design-system` currently demonstrates the design system as a local-only closable workspace tab when `VITE_APP_VISIBILITY_PROFILE=local`:

- Color system.
- Typography.
- Spacing.
- Button system.
- Status system.
- Card system.
- Modal system.
- Table system.
- Admin Management Page contract.
- Tabs system.
- Timeline / Journey system.
- Chat system.
- Toolbar system.
- Reusable component contracts.

## 19. Completed Assets

Current public assets include:

- Login illustration.
- CRM workspace screenshot.
- Assistant workspace screenshot.
- OpenEye video call screenshot.
- OpenEye share-selection screenshot.
- HaloBCA customer-side screenshots.
- Webchat customer-side screenshots.
- WhatsApp customer-side screenshots.
- Monitoring assets under `public/screenshots/monitoring/`: `home-agent.png`, `home-tl-spv.png`, and `monitor-rtfm-om.png`. Physically cropped to remove the original shell; old assets retained.
- WhatsApp customer avatar.
- Icons and favicon.

## 20. Current Validation Baseline

Latest Common Phrase / employee-audit release on 2026-10-26: restored list/query/Add/Edit presentation, numeric employee IDs, and unchanged `1234-Admin` labels passed local API and customer-build browser acceptance, lint/build, existing Node/Python API tests, server typecheck, and targeted ID/audit regression checks. Feature commit `1dad941` is confirmed successfully deployed to Production with successful GitHub CI. Public HTTP checks passed; online browser interaction checks timed out and are not claimed complete. The attachment-only validation and deployment results below are historical records from previous deliveries.

Attachment delivery validation recorded at 2026-10-20 11:53 +08:00:

- All 12 tests passed with `node --experimental-strip-types --test src/utils/attachmentRules.test.ts`: formats/caps, no Email quantity/aggregate selection cap, independent mock MIME serialization and binary-searched 10 MB edge, source ownership, metadata/reference validity, retained old Blob bytes/URLs, and category deletion guards.
- Final `npm run lint` and `npm run build` succeeded after all layer/CSS fixes. Frontend TypeScript diagnostics: 147 baseline versus 146 current, with no newly introduced errors; diagnostics are not globally clean. Existing large chunk warning remains.
- Full frontend TypeScript comparison using original HEAD tracked files through a virtual compiler found 147 baseline diagnostics versus 146 current, with no new diagnostics. A local Email map annotation removes one existing widened-literal diagnostic; global TypeScript success is not claimed.
- CUA browser checks at `http://127.0.0.1:5175` verified login/direct management tab entry, safe 8 MB PDF upload with auto-name/blank Remark, Email repeated Add and image selection above 10 MB, Send blocking with draft preservation, Save Draft/reopen restoration, removal then successful Send/Sent preview, all three chat attachment send modes, session isolation, sensitive-word atomic blocking/recovery, customer Email Add/layering and oversize preservation, and actual sent-image preview after catalog deletion.
- CUA checked management at 1366x768 and 1920x1080, with document width equal to viewport width and no horizontal overflow; customer Email layers, body scrolling, and the fixed Send toolbar were usable at 1280x720. No deployment, commit, or push was performed or requested for this delivery.

Earlier recorded validation and deployment history:

- ESLint passed.
- Production build passed with existing large chunk warning.
- Browser smoke checks passed for workspace management-page tabs: left-menu open/reuse, close fallback, direct URL bridge, active PSTN tab coexistence, and customer/local visibility profile behavior.
- Email browser smoke checks passed for customer/local menu visibility, menu/tab lifecycle, shared customer context, `CRM / Email`, the shared CRM screenshot, dynamic CRM tabs, Reply/Send, Save Draft, Ignore, Trash recovery, search, Ticket, state reset, and 1366x768 / 1440x900 / 1920x1080 layout widths without page overflow.
- Latest Vercel production deployment: commit `5296bb418a34f0e5bd6d8e8ed75286804b5378ff` (`feat: deliver shared attachments and management updates`), covering all 49 authorized working changes, pushed to `origin/main` and automatically deployed through Git integration at `https://netinfo-aicc-demo-v2.vercel.app`. GitHub Production deployment `7199695653` succeeded (created `2026-10-20T12:30:16Z`, `2026-10-20 20:30:16 +08:00`); Vercel commit status: “Deployment has completed”. Existing customer profile (`VITE_APP_VISIBILITY_PROFILE=customer`, `VITE_ENABLE_ADMIN_MENUS=true`) and bundled demo modes preserved. Local tests, lint, build, and browser checks explicitly skipped at the user's request; Vercel platform deployment build succeeded, with no new smoke verification claimed.

## 21. Known Demo Boundaries

- No backend API integration.
- No real CRM SSO handoff.
- No real voice/video protocol.
- No real OpenEye integration.
- No real WhatsApp / HaloBCA / Webchat gateway.
- No real Email mailbox, SMTP, attachment, template deployment, record inquiry, or Ticket backend integration.
- No real routing engine.
- No production persistence.
- No automated Playwright test suite.
- Employee Management is local-only mock data and does not connect to real LDAP, HR, workforce management, permission, or employee skill backends.

## 22. Current Branch State at Handoff

- Expected branch: `main`.
- Expected remote: `origin/main`.
- Future maintainers should run `git status --short --branch` before making changes.
