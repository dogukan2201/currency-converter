# Currency Converter

Project Description (English):
This project is a currency conversion application built using Vite and React. The application allows users to enter an amount in one currency and convert it to another currency using real-time exchange rates from an API. The user inputs the amount, selects the currencies, and the application displays the converted amount based on the latest exchange rates retrieved from the API.

Proje Açıklaması (Türkçe):
Bu proje, Vite ve React kullanılarak geliştirilmiş bir döviz çeviri uygulamasıdır. Uygulama, kullanıcıların bir para biriminde miktar girmesine ve bunu başka bir para birimine, API'den alınan gerçek zamanlı döviz kurlarıyla çevirmesine olanak tanır. Kullanıcı, miktarı girdikten sonra para birimlerini seçer ve uygulama, API'den alınan en güncel döviz kurlarına göre çevrilen miktarı gösterir.

## Setup

Run `npm install` and copy `.env.example` to `.env`. Set `VITE_CURRENCY_API_KEY` to your freecurrencyapi key, then run `npm run dev`.

Vite includes this value in the client bundle. Use a server-side proxy for credentials that must remain private.
