# Обзор связей данных

Этот документ описывает основные связи между файлами в каталоге `2025-10-27` и поясняет, как идентификаторы и логические поля связывают сущности бухгалтерской и туристической системы.

## Клиенты и контактные данные
- Клиенты описываются в `Clients.json`; ключ `Client Id` используется вместе с контактной информацией (ФИО, адрес, телефоны, банковские реквизиты).【F:2025-10-27/Clients.json†L1-L15】【F:2025-10-27/Clients.json†L49-L65】
- Таблица адресов доставки (`LiefAdressen.json`) повторяет `Client Id`, чтобы задать несколько адресов; таблица доставок (`Deliveries.json`) хранит `LAdresseID`, указывающий на адрес клиента и связывает его с конкретным заказом через `Account Id`.【F:2025-10-27/LiefAdressen.json†L1-L12】【F:2025-10-27/Deliveries.json†L1-L12】
- Журнал задач (`Tasks.json`) использует `Account ID` и опционально `Client Id`, фиксируя поручения по заказам и клиентам.【F:2025-10-27/Tasks.json†L1-L12】

## Заказы и учетные записи
- Заказы в `Orders.json` идентифицируются по `Account Id` и содержат ссылку на клиента (`Client Id`), даты, суммы и тексты напоминаний.【F:2025-10-27/Orders.json†L1-L15】
- Тот же `Account Id` применяется в `Services.json` для привязки услуг к заказу, в платежах (`Payments.json`), планах оплат (`PayPlans.json`), доставках (`Deliveries.json`) и логе действий (`Log.json`).【F:2025-10-27/Services.json†L3963-L3972】【F:2025-10-27/Payments.json†L1-L15】【F:2025-10-27/PayPlans.json†L1-L8】【F:2025-10-27/Deliveries.json†L1-L12】【F:2025-10-27/Log.json†L1-L9】
- `OpenBalances.json` хранит остатки по документам поставщиков, связывая `SupplierDocId` с заказом через `Account Id` (если заполнен).【F:2025-10-27/OpenBalances.json†L1-L8】

## Платежи и документы поставщиков
- Справочник методов оплаты (`PaymentMethods.json`) перечисляет доступные методы, которые текстом повторяются в `Payments.json` для классификации поступлений и списаний.【F:2025-10-27/PaymentMethods.json†L1-L18】【F:2025-10-27/Payments.json†L1-L15】
- Платежи могут ссылаться на документы поставщика (`SupplierDocId`), соединяя оплату с конкретной накладной из `SupplierDocs.json`. Сами документы поставщика привязаны к услугам через `ServiceId`, что делает цепочку «поставщик → услуга → заказ».【F:2025-10-27/Payments.json†L1-L15】【F:2025-10-27/SupplierDocs.json†L1-L13】【F:2025-10-27/Services.json†L3963-L3972】
- `Suppliers.json` задаёт справочник поставщиков и используется полем `SupplierId` в `Services.json` и связанных документах для идентификации контрагентов.【F:2025-10-27/Suppliers.json†L1-L13】【F:2025-10-27/Services.json†L3963-L3972】

## Услуги и специализации
- Базовая таблица `Services.json` хранит `ServiceId`, тип услуги (`Service`), ссылку на заказ (`Account Id`) и, при необходимости, поставщика (`SupplierId`).【F:2025-10-27/Services.json†L3963-L3972】
- Типовые подтаблицы (Reise, Pauschal, Visa, страхование, дополнительные услуги) используют `ServiceId`, чтобы сохранить специфику:
  - `ReiseServices.json` — детали бронирований (маршрут, даты, лимиты).【F:2025-10-27/ReiseServices.json†L1-L20】
  - `PauschaleServices.json` — пакетные туры с `ProduktID`, опциями и суммами; `TeilnehmerPausch.json` хранит участников пакета по `PauschLeistId`.【F:2025-10-27/PauschaleServices.json†L1-L25】【F:2025-10-27/TeilnehmerPausch.json†L1-L12】
  - `FreieServices.json` — дополнительные услуги со свободным описанием (`Beschreibung`) и ценами, привязанные к `ServiceId`.【F:2025-10-27/FreieServices.json†L6078-L6088】
  - `VersServices.json` и `VersTeilnehmer.json` описывают страховые услуги и застрахованных участников, связанные через `VersInRgID`; тарифы определяются в `VersPosten.json` по `TarifID`.【F:2025-10-27/VersServices.json†L1-L14】【F:2025-10-27/VersTeilnehmer.json†L1-L12】【F:2025-10-27/VersPosten.json†L1-L13】
  - `VisenServices.json` содержит параметры визовых услуг (страна, тариф, количество), а `TravellerVisa.json` и `KinderInVisa.json` уточняют заявителей по `VisaInRgID` и `TeilnId`. Дополнительные справочники `VisenPosten.json` (тарифы по `Visa_ID`) и `VisumKategories.json` (категории виз) расширяют описания.【F:2025-10-27/VisenServices.json†L1-L25】【F:2025-10-27/TravellerVisa.json†L1-L25】【F:2025-10-27/KinderInVisa.json†L1-L12】【F:2025-10-27/VisenPosten.json†L1-L13】【F:2025-10-27/VisumKategories.json†L1-L8】

## Бронирования и участники поездок
- `ReiseServices.json` связывает услугу с конкретным бронированием (`ReiseServiceId`), а `travellers.json` перечисляет участников по тому же идентификатору, фиксируя цены, тарифы и статусы. Детали перелётов и иных сегментов маршрута хранятся в `ReiseLeistungen.json` и также указывают на `ReiseServiceId`.【F:2025-10-27/ReiseServices.json†L1-L20】【F:2025-10-27/travellers.json†L1-L12】【F:2025-10-27/ReiseLeistungen.json†L1-L12】
- Те же участники могут иметь визовые карточки (`TravellerVisa.json`) через `TeilnId`, что связывает туристов с визовыми пакетами и страховыми услугами, если они оформлены на тех же лиц.【F:2025-10-27/TravellerVisa.json†L1-L25】【F:2025-10-27/VisenServices.json†L1-L25】

## Пакетные продукты
- Каталог `PauProduktArt.json` определяет наборы услуг (матчи, описание, параметры калькуляции). Эти `ProduktId` используются в `PauschaleServices.json`, а `TeilnehmerPausch.json` распределяет стоимость по участникам, что связывает продукт → услуга → заказ. Дополнительно, пакеты включают расчёт НДС и опций (OptionTage, OptionFix) с привязкой к конкретным клиентам и заказам через `ServiceId` и `Account Id`.【F:2025-10-27/PauProduktArt.json†L1-L13】【F:2025-10-27/PauschaleServices.json†L1-L25】【F:2025-10-27/TeilnehmerPausch.json†L1-L12】【F:2025-10-27/Services.json†L3963-L3972】

## Финансовые остатки и планирование
- `OpenBalances.json` отслеживает неоплаченные суммы по документам поставщиков (`SupplierDocId`), поддерживая баланс между расходами и оплатами заказов.【F:2025-10-27/OpenBalances.json†L1-L8】
- `PayPlans.json` планирует будущие платежи по заказам через `Account ID` и сумму `PaySum`. Совокупно с `Payments.json` это позволяет сопоставлять план-факт по каждой учетной записи.【F:2025-10-27/PayPlans.json†L1-L8】【F:2025-10-27/Payments.json†L1-L15】

## Текстовые блоки и индикатор TA FEES
- В `FreieServices.json` поле `Beschreibung` хранит произвольный текст по дополнительной услуге. Запись с `FreieLeistungenID` 406 содержит текст `TA FEES` и цену `PreisVK`, а связанный `ServiceId` 67880 выводит на заказ `Account Id` 18765 в `Orders.json`. Согласно правилу, используемому в работе, наличие текста `TA FEES` означает, что заказ закрыт и указанная сумма `PreisVK` отражает заработок по нему.【F:2025-10-27/FreieServices.json†L6078-L6088】【F:2025-10-27/Services.json†L148620-L148627】【F:2025-10-27/Orders.json†L307233-L307248】

