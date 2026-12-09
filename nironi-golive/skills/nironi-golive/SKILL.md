---
name: nironi-golive
description: Stato, regole e task residui per chiudere il progetto Nironi Gioielli (staging nironigioielli.propagandaadv.com) e prepararlo al go-live. Usala quando si riprende il lavoro su Nironi, footer, pagine legali, WooCommerce, cookie, SEO, redirect.
---

# Nironi Gioielli – ripresa lavori go-live (aggiornato 2026-12-09)

## Contesto
- Staging: https://nironigioielli.propagandaadv.com (WordPress 7.2, Elementor Pro 4.4 con editor atomico, WooCommerce 11.3, tema Twenty Twenty-Five). Produzione (WPBakery) = nironigioielli.it: NON toccare.
- Connettore MCP: `Nironi_Gioielli` (Royal MCP). Tool `mcp__Nironi_Gioielli__*`; schemi da caricare con ToolSearch `select:`.
- Lavori solo su staging. Prima di modifiche forti: backup UpdraftPlus (`updraftplus_trigger_backup`; la chiamata va in timeout a 60s ma il backup parte: verificare con `updraftplus_list_backups`). Backup di oggi: `499af118f0717d51`.
- Copy italiano, tono caldo e professionale. Dati mancanti = segnaposto `[DA CONFERMARE CON IL CLIENTE]`. MAI inserire IBAN, password o chiavi API (le inserisce Giovanni).
- NON fare: togliere noindex, migrare dominio, SSL, Search Console, IBAN/credenziali pagamento.

## Dati ufficiali (timbro del cliente)
Nironi S.a.s. di Nironi Gianpaolo & C. – Via Gonzaga, 1 – 42017 Novellara (RE) – Tel. 0522 654273 – PEC nironi@legalmail.it – info@nironigioielli.it – C.F. e P.IVA 01217690351 – SDI USAL8PV – R.I. 15193 – REA RE-168737 (CCIAA Reggio Emilia).

## FATTO
- Backup pre-go-live.
- Footer template 50: ragione sociale uniformata, indirizzo, C.F./P.IVA, REA/R.I., PEC (nei paragrafi esistenti con `<br>`). Nota: la PEC sta nel paragrafo del telefono che ha link `tel:` → da separare/sistemare.
- Pagine 174 (Termini), 170 (Spedizioni), 172 (Politica di reso): bozza completa con segnaposto, verificate sul frontend.
- Privacy Policy 98: tolto `www.ilpolodigitale.com` (sito di altro cliente) → nironigioielli.it; ragione sociale uniformata in 8 punti. NON ancora aggiunte le sezioni e-commerce (ordini, account, pagamenti, spedizioni/corrieri, conservazione fiscale, base giuridica contratto).
- Pagine doppie 3, 124, 9: già in bozza, lasciate così.

## Tecniche e limiti scoperti (importante)
- `elementor_add_widget` rifiuta `e-div-block` come parent e se si inserisce `e-div-block` lo salva come widget rotto (non renderizza). NON usarlo per contenuti atomici.
- Funziona: `wp_update_post_meta` su `_elementor_data` passando un array JSON completo (mantenere container con classe `e-3309f2fa-c54e`, h1 con `g-4ceaa22`+`e-7699c1f7-a671`, h2 `g-c2c5362` (classe globale titolo), paragrafi `g-975bcf1`). Verificare con curl sul frontend. La risposta ripete il valore due volte: costa molto contesto, quindi scrivere una pagina per volta.
- `elementor_replace_text` va bene per testi esistenti (usa `&amp;` per la &).
- `wp_update_option`/`wp_get_option` funzionano solo per opzioni in allowlist Royal MCP (lettura E scrittura). Alla chiusura della sessione precedente le opzioni WooCommerce risultavano ancora bloccate nonostante l'allowlist fosse stata compilata: riprovare in sessione nuova (il connettore potrebbe aver bisogno di riconnessione).
- Il connettore Nironi_Gioielli NON espone `wp_install_plugin`, `wp_update_plugin`, `wp_delete_plugin`. Esistono `wp_activate_plugin`/`wp_deactivate_plugin` solo su altri connettori. Per installare/aggiornare plugin: bacheca WP, o chiedere a Giovanni.
- Trascrizione audio: ffmpeg disponibile, whisper "base" via faster-whisper dà testo illeggibile. L'audio della visita (WhatsApp_Audio_2026-12-09_at_15.23.31.mp4, ~30 min) NON è stato trascritto: chiedere a Giovanni di incollare le richieste.

## DA FARE (in ordine)
0. Controlli iniziali: `wp_get_option woocommerce_terms_page_id`. Se bloccata, chiedere a Giovanni di aggiungere in Royal MCP → "Allowlisted plugin options" (lettura+scrittura): woocommerce_terms_page_id, wp_page_for_privacy_policy, woocommerce_bacs_settings, woocommerce_bacs_accounts, woocommerce_prices_include_tax, woocommerce_calc_taxes, woocommerce_email_from_name, woocommerce_email_from_address, woocommerce_email_header_image, woocommerce_email_footer_text, woocommerce_ship_to_countries, woocommerce_specific_ship_to_countries.
1. Richieste del cliente dalla visita del 9/12: farsele incollare, applicarle, verificarle.
2. WooCommerce (se le opzioni sono sbloccate): terms page 174 e privacy 98; BACS attivo con istruzioni ma campi conto VUOTI; prezzi IVA inclusa 22%; mittente email "Nironi Gioielli" <info@nironigioielli.it>, logo, footer con dati legali. Zona spedizioni "Italia" e ritiro a Novellara: serve bacheca WP (nessun tool).
3. Footer: separare la PEC dal link tel; aggiungere link Cookie Policy quando esiste la pagina.
4. Privacy Policy 98: aggiungere sezioni e-commerce.
5. Pagina Offerte (ID 305, vuota): collegare ai prodotti in saldo o messaggio gentile "Al momento non ci sono offerte attive" con link al catalogo.
6. Catalogo: brand (taxonomy `product_brand`) con prodotti: Giovanni Raspini 10, Hamilton 1. VUOTI: Seiko, Festina, Mirco Visconti, Zancan, Spadarella, Oro, Gioielli Nironi, Argento. Categorie vuote: Anelli, Home. Il menu mostra anche sotto-voci Uomo/Donna/Anelli: verificare che non portino ad archivi vuoti; archivi vuoti con messaggio gradevole (template 320 "Archivio prodotti / Brand Nironi").
7. Cookie: Complianz (o CMP agenzia) da installare in bacheca; opt-in UE; Cookie Policy; Google Maps in Contatti (ID 94) bloccata fino al consenso. I tool `complianz_*` esistono sul connettore una volta installato.
8. SEO: Yoast/Rank Math da installare; poi `yoast_update_meta` / `wp_update_seo_meta` per title+description di tutte le pagine pubbliche, categorie e brand; JSON-LD JewelryStore/LocalBusiness (orari [DA CONFERMARE]); alt text immagini; WebP/compressione.
9. Redirect 301 dal vecchio nironigioielli.it ai nuovi URL con plugin redirect (tool `redirection_*` disponibili dopo installazione). Preparare prima la mappa (slug vecchie vs nuove).
10. Manutenzione: aggiornare Elementor+Pro 4.4.3, WooCommerce 11.3.1, UpdraftPlus 1.26.17, Royal MCP 2.0.x (ULTIMO: può rompere la connessione); eliminare "WooCommerce Custom Product Addons Free" (inattivo). Mobile, console, link rotti, pagina 404 (template 328).
11. Ordine di prova con bonifico (`wc_create_order` o checkout) → mail conferma → annullare e cancellare.
12. Verifica finale di ogni pagina modificata sul frontend (curl o `wp_verify_rendered_page`, limite 10 chiamate/min/URL).

## Segnaposto aperti da girare al cliente
Data aggiornamento Termini; metodi di pagamento extra (carta/PayPal); spedizioni estero; giorni di preparazione e consegna; costo spedizione standard; soglia spedizione gratuita; corriere e assicurazione; orari di apertura (ritiro e schema LocalBusiness); chi paga il reso e imballaggio; esclusioni dal reso (incisioni, anelli ridimensionati); garanzia convenzionale marchi; foro per non consumatori (proposto Reggio Emilia).

## Report finale richiesto (in italiano)
1) attività completate con pagina/template; 2) elenco segnaposto per il cliente; 3) checklist go-live punto per punto (inclusi i punti di Giovanni: noindex, migrazione dominio, SSL, Search Console, IBAN e credenziali).
