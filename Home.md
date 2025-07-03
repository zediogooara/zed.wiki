![](_page_0_Picture_0.jpeg)

![](_page_0_Picture_1.jpeg)

![](_page_0_Picture_2.jpeg)

# **Integration Manual**

API Version: 3

Database Version: >=2024

Document´s Review: 1.0

On: Jan, 2024

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 1/214

![](_page_0_Picture_13.jpeg)

![](_page_0_Picture_14.jpeg)

![](_page_1_Picture_0.jpeg)

[Changes](#page-10-0) [Introduction](#page-10-1) [About the Zone Soft API - ZSAPI](#page-10-2) [Legal Note](#page-11-0) [Terms Used in This Document](#page-11-1) [Nomenclatures](#page-12-0) [Requests](#page-12-1) [Responses](#page-14-0) [Responses - Listings](#page-14-1) [Communication Guide for support requests to api@zonesoft.org](#page-16-0) [Conventions for Data Types](#page-17-0) [Access](#page-18-0) [Interfaces ZSAPI](#page-19-0) *[Interface::](#page-19-1)*[Breaks](#page-19-1) [Action::](#page-19-2)*[getInstances](#page-19-2) [Interface::](#page-20-0)*[Cancellations](#page-20-0) [Action::](#page-20-1)*[getInstances](#page-20-1) [Interface::](#page-21-0)*[Cards](#page-21-0) [Action::](#page-21-1)*[deleteInstances](#page-21-1)* [Action::](#page-22-0)*[getInstance](#page-22-0)* [Action::](#page-23-0)*[getInstances](#page-23-0)* [Action::](#page-24-0)*[getInstancesToDelete](#page-24-0)* [Action::](#page-24-1)*[getInstancesToSync](#page-24-1)* [Action::](#page-26-0)*[saveInstances](#page-26-0)* [Action::](#page-26-1)*[setFullSync](#page-26-1) [Interface::](#page-27-0)*[Cardsseries](#page-27-0) [Action::](#page-27-1)*[deleteInstances](#page-27-1)* [Action::](#page-28-0)*[getInstance](#page-28-0)* [Action::](#page-29-0)*[getInstances](#page-29-0)* [Action::](#page-29-1)*[getInstancesToDelete](#page-29-1)* [Action::](#page-30-0)*[getInstancesToSync](#page-30-0)* [Action::](#page-31-0)*[saveInstances](#page-31-0) [Interface::](#page-31-1)*[Cashflowmotives](#page-31-1) [Action::](#page-31-2)*[getInstance](#page-31-2)* [Action::](#page-34-1)*[getInstances](#page-34-1)* [Action::getInstancesToSync](#page-33-0) *[Interface::](#page-34-0)*[Cashoutflows](#page-34-0)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 2/214

![](_page_1_Picture_8.jpeg)

![](_page_2_Picture_0.jpeg)

[Action::](#page-34-1)*[getInstances](#page-34-1) [Interface::](#page-34-2)*[Categories](#page-34-2) [Action::](#page-35-0)*[deleteInstances](#page-35-0)* [Action::](#page-36-0)*[getInstance](#page-36-0)* [Action::](#page-36-1)*[getInstances](#page-36-1)* [Action::](#page-37-0)*[getInstancesToDelete](#page-37-0)* [Action::](#page-38-0)*[getInstancesToSync](#page-38-0)* [Action::](#page-39-0)*[saveInstances](#page-39-0)* [Action::](#page-40-0)*[setFullSync](#page-40-0) [Interface::](#page-40-1)*[Characteristics](#page-40-1) [Action::](#page-40-2)*[deleteInstances](#page-40-2)* [Action::](#page-41-0)*[getInstance](#page-41-0)* [Action::](#page-42-0)*[getInstances](#page-42-0)* [Action::](#page-42-1)*[getInstancesToDelete](#page-42-1)* [Action::](#page-43-0)*[getInstancesToSync](#page-43-0)* [Action::](#page-44-0)*[saveInstances](#page-44-0) [Interface::](#page-44-1)*[Clients](#page-44-1) [Action::](#page-45-0)*[deleteInstances](#page-45-0)* [Action::](#page-46-0)*[getInstance](#page-46-0)* [Action::](#page-46-1)*[getInstances](#page-46-1)* [Action::](#page-47-0)*[getInstancesToDelete](#page-47-0)* [Action::](#page-48-0)*[getInstancesToSync](#page-48-0)* [Action::](#page-48-1)*[saveInstances](#page-48-1)* [Action::](#page-49-0)*[setFullSync](#page-49-0)* [Action::](#page-49-1)*[setInstancesAsInactive](#page-49-1) [Interface::](#page-50-0)*[Couverts](#page-50-0) [Action::](#page-50-1)*[deleteInstances](#page-50-1)* [Action::](#page-51-0)*[getInstance](#page-51-0)* [Action::](#page-52-0)*[getInstances](#page-52-0)* [Action::](#page-53-0)*[getInstancesToDelete](#page-53-0)* [Action::](#page-53-1)*[getInstancesToSync](#page-53-1)* [Action::](#page-54-0)*[saveInstances](#page-54-0) [Interface::](#page-55-0)*[Discounttickets](#page-55-0) [Action::](#page-55-1)*[getInstance](#page-55-1)* [Action::](#page-56-0)*[getInstances](#page-56-0) [Interface::](#page-56-1)*[Documents](#page-56-1) [Action::](#page-56-2)*[getCounterBalancesInstancesFromDocument](#page-56-2)* [Action::](#page-57-0)*[getDocumentsHeaders](#page-57-0)* [Action::](#page-58-0)*[getInstance](#page-58-0)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 3/214

![](_page_3_Picture_0.jpeg)

[Action::](#page-59-0)*[getInstances](#page-59-0)* [Action::](#page-60-0)*[getPaymentDocInstancesFromDocument](#page-60-0)* [Action::](#page-61-0)*[saveATCode](#page-61-0)* [Action::](#page-62-0)*[saveATTransportInstance](#page-62-0)* [Action::](#page-62-1)*[saveInstances](#page-62-1)* [Action::](#page-63-0)*[setInstanceAsNulled](#page-63-0) [Interface::](#page-64-0)*[Exemptionreasons](#page-64-0) [Action::](#page-64-1)*[deleteInstances](#page-64-1)* [Action::](#page-65-0)*[getInstance](#page-65-0)* [Action::](#page-66-0)*[getInstances](#page-66-0)* [Action::](#page-67-0)*[getInstancesToDelete](#page-67-0)* [Action::](#page-68-0)*[getInstancesToSync](#page-68-0)* [Action::](#page-68-1)*[saveInstances](#page-68-1)* [Action::](#page-69-0)*[setFullSync](#page-69-0) [Interface::](#page-69-1)*[Families](#page-69-1) [Action::](#page-69-2)*[deleteInstances](#page-69-2)* [Action::](#page-70-0)*[getInstance](#page-70-0)* [Action::](#page-71-0)*[getInstances](#page-71-0)* [Action::](#page-72-0)*[getInstancesToDelete](#page-72-0)* [Action::](#page-72-1)*[getInstancesToSync](#page-72-1)* [Action::](#page-73-0)*[saveInstances](#page-73-0)* [Action::](#page-74-0)*[setFullSync](#page-74-0) [Interface::](#page-74-1)*[Groups](#page-74-1) [Action::](#page-75-0)*[getInstance](#page-75-0)* [Action::](#page-75-1)*[getInstances](#page-75-1)* [Action::](#page-76-0)*[getInstancesToDelete](#page-76-0)* [Action::](#page-77-0)*[getInstancesToSync](#page-77-0)* [Action::](#page-77-1)*[saveInstances](#page-77-1) [Interface::](#page-78-0)*[Happyhours](#page-78-0) [Action::](#page-78-1)*[deleteInstances](#page-78-1)* [Action::](#page-79-0)*[getInstance](#page-79-0)* [Action::](#page-80-0)*[getInstances](#page-80-0)* [Action::](#page-80-1)*[getInstancesToDelete](#page-80-1)* [Action::](#page-81-0)*[getInstancesToSync](#page-81-0)* [Action::](#page-82-0)*[saveInstances](#page-82-0) [Interface::](#page-82-1)*[Invoicedocuments](#page-82-1) [Action::](#page-83-0)*[getInstance](#page-83-0)* [Action::](#page-84-0)*[getInstances](#page-84-0)* [Action::](#page-84-1)*[saveInstance](#page-84-1)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 4/214

![](_page_4_Picture_0.jpeg)

[Action::](#page-87-0)*[setInstanceAsNulled](#page-87-0) [Interface::](#page-88-0)*[Movements](#page-88-0) [Action::](#page-88-1)*[getInstance](#page-88-1)* [Action::](#page-89-0)*[getInstances](#page-89-0)* [Action::](#page-90-0)*[getInstancesToSync](#page-90-0) [Interface::](#page-91-0)*[Numdocseries](#page-91-0) [Action::](#page-91-1)*[getInstances](#page-91-1)* [Action::](#page-91-2)*[saveInstances](#page-91-2) [Interface::](#page-92-0)*[Operators](#page-92-0) [Action::](#page-92-1)*[deleteInstances](#page-92-1)* [Action::](#page-93-0)*[getActiveInstances](#page-93-0)* [Action::](#page-94-0)*[getInactiveInstances](#page-94-0)* [Action::](#page-95-0)*[getInstance](#page-95-0)* [Action::](#page-95-1)*[getInstances](#page-95-1)* [Action::](#page-96-0)*[getInstancesToSync](#page-96-0)* [Action::](#page-97-0)*[saveInstances](#page-97-0)* [Action::](#page-97-1)*[setFullSync](#page-97-1) [Interface::](#page-98-0)*[Options](#page-98-0) [Action::](#page-98-1)*[deleteInstances](#page-98-1)* [Action::](#page-99-0)*[getInstance](#page-99-0)* [Action::](#page-100-0)*[getInstances](#page-100-0)* [Action::](#page-100-1)*[getInstancesToDelete](#page-100-1)* [Action::](#page-101-0)*[getInstancesToSync](#page-101-0)* [Action::](#page-102-0)*[saveInstances](#page-102-0) [Interface::](#page-102-1)*[Paymentoptions](#page-102-1) [Action::](#page-103-0)*[getInstance](#page-103-0)* [Action::](#page-103-1)*[getInstances](#page-103-1) [Interface::](#page-104-0)*[Paymenttypes](#page-104-0) [Action::](#page-104-1)*[deleteInstances](#page-104-1)* [Action::](#page-105-0)*[getInstance](#page-105-0)* [Action::](#page-106-0)*[getInstances](#page-106-0)* [Action::](#page-107-0)*[getInstancesToDelete](#page-107-0)* [Action::](#page-107-1)*[getInstancesToSync](#page-107-1)* [Action::](#page-108-0)*[saveInstances](#page-108-0)* [Action::](#page-109-0)*[setFullSync](#page-109-0) [Interface::](#page-109-1)*[Productioncentres](#page-109-1) [Action::](#page-109-2)*[deleteInstances](#page-109-2)* [Action::](#page-110-0)*[getInstance](#page-110-0)* [Action::](#page-111-0)*[getInstances](#page-111-0)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 5/214

![](_page_4_Picture_7.jpeg)

![](_page_4_Picture_8.jpeg)

![](_page_5_Picture_0.jpeg)

[Action::](#page-112-0)*[getInstancesToDelete](#page-112-0)* [Action::](#page-112-1)*[getInstancesToSync](#page-112-1)* [Action::](#page-113-0)*[saveInstances](#page-113-0) [Interface::](#page-114-0)*[Products](#page-114-0) [Action::](#page-114-1)*[deleteInstances](#page-114-1)* [Action::](#page-115-0)*[getInstance](#page-115-0)* [Action::](#page-115-1)*[getInstances](#page-115-1)* [Action::](#page-116-0)*[getInstancesToDelete](#page-116-0)* [Action::](#page-117-0)*[getInstancesToSync](#page-117-0)* [Action::](#page-118-0)*[getNextCodigo](#page-118-0)* [Action::](#page-118-1)*[saveInstances](#page-118-1)* [Action::](#page-119-0)*[setFullSync](#page-119-0) [Interface::](#page-119-1)*[Productstocks](#page-119-1) [Action::](#page-119-2)*[getCurrentStockInstances](#page-119-2)* [Action::](#page-121-0)*[getCurrentStockInstancesByBarcode](#page-121-0)* [Action::](#page-122-0)*[getCurrentStockInStores](#page-122-0)* [Action::](#page-123-0)*[getStockInstanceByDate](#page-123-0) [Interface::](#page-125-0)*[Productstocksmovements](#page-125-0) [Action::](#page-125-1)*[getInstances](#page-125-1) [Interface::](#page-126-0)*[Properties](#page-126-0) [Action::](#page-127-0)*[getInstance](#page-127-0)* [Action::](#page-127-1)*[getInstances](#page-127-1)* [Action::](#page-128-0)*[getInstancesToDelete](#page-128-0)* [Action::](#page-128-1)*[getInstancesToSync](#page-128-1)* [Action::](#page-129-0)*[saveInstances](#page-129-0)* [Action::](#page-130-0)*[setFullSync](#page-130-0) [Interface::](#page-130-1)*[Reasonbreaks](#page-130-1) [Action::](#page-130-2)*[deleteInstances](#page-130-2)* [Action::](#page-131-0)*[getInstance](#page-131-0)* [Action::](#page-132-0)*[getInstances](#page-132-0)* [Action::](#page-133-0)*[getInstancesToDelete](#page-133-0)* [Action::](#page-133-1)*[getInstancesToSync](#page-133-1)* [Action::](#page-134-0)*[saveInstances](#page-134-0)* [Action::](#page-135-0)*[setFullSync](#page-135-0) [Interface::](#page-135-1)*[Sales](#page-135-1) [Action::](#page-135-2)*[getInstance](#page-135-2)* [Action::](#page-136-0)*[getInstancesFromDocument](#page-136-0) [Interface::](#page-137-0)*[Salesday](#page-137-0) [Action::](#page-138-0)*[getInstance](#page-138-0)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 6/214

![](_page_5_Picture_7.jpeg)

![](_page_5_Picture_8.jpeg)

![](_page_6_Picture_0.jpeg)

[Action::](#page-138-1)*[getInstances](#page-138-1)* [Action::](#page-139-0)*[saveInstances](#page-139-0)* [Interface::Salessessions](#page-140-0) [Action::](#page-140-1)*[closeSaleSession](#page-140-1)* [Action::](#page-141-0)*[getInstance](#page-141-0)* [Action::](#page-141-1)*[getOpenSaleSessionInstance](#page-141-1)* [Action::](#page-142-0)*[saveInstances](#page-142-0) [Interface::](#page-143-0)*[Salesstations](#page-143-0) [Action::](#page-143-1)*[deleteInstances](#page-143-1)* [Action::](#page-144-0)*[getInstance](#page-144-0)* [Action::](#page-144-1)*[getInstances](#page-144-1)* [Action::](#page-145-0)*[getInstancesToDelete](#page-145-0)* [Action::](#page-146-0)*[getInstancesToSync](#page-146-0)* [Action::](#page-147-0)*[getInstancesWithSettings](#page-147-0)* [Action::](#page-147-1)*[getInstanceWithSettings](#page-147-1)* [Action::](#page-147-2)*[saveInstances](#page-147-2) [Interface::](#page-147-3)*[Saleszones](#page-147-3) [Action::](#page-148-0)*[getInstance](#page-148-0)* [Action::](#page-148-1)*[getInstances](#page-148-1)* [Action::](#page-149-0)*[getInstancesToDelete](#page-149-0)* [Action::](#page-150-0)*[getInstancesToSync](#page-150-0)* [Action::](#page-151-0)*[saveInstances](#page-151-0)* [Interface::Signeddocumentscounts](#page-151-1) [Action::](#page-151-2)*[getInstance](#page-151-2) [Interface::Stores](#page-152-0)* [Action::](#page-152-1)*[getInstance](#page-152-1)* [Action::](#page-153-0)*[getInstances](#page-153-0)* [Action::](#page-154-0)*[getInstanceWithSettings](#page-154-0)* [Action::](#page-155-0)*[saveInstances](#page-155-0)* [Interface::Subcategories](#page-155-1) [Action::](#page-156-0)*[deleteInstances](#page-156-0)* [Action::](#page-157-0)*[getInstance](#page-157-0)* [Action::](#page-157-1)*[getInstances](#page-157-1)* [Action::](#page-158-0)*[getInstancesToDelete](#page-158-0)* [Action::](#page-159-0)*[getInstancesToSync](#page-159-0)* [Action::](#page-159-1)*[saveInstances](#page-159-1) [Interface::Subfamilies](#page-160-0)* [Action::](#page-160-1)*[deleteInstances](#page-160-1)* [Action::](#page-161-0)*[getInstance](#page-161-0)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 7/214

![](_page_7_Picture_0.jpeg)

[Action::](#page-162-0)*[getInstances](#page-162-0)* [Action::](#page-163-0)*[getInstancesFromFamily](#page-163-0)* [Action::](#page-163-1)*[getInstancesToDelete](#page-163-1)* [Action::](#page-164-0)*[getInstancesToSync](#page-164-0)* [Action::](#page-165-0)*[saveInstances](#page-165-0)* [Action::](#page-165-1)*[setFullSync](#page-165-1)* [Interface::Suppliers](#page-166-0) [Action::](#page-166-1)*[deleteInstances](#page-166-1)* [Action::](#page-167-0)*[getInstance](#page-167-0)* [Action::](#page-168-0)*[getInstances](#page-168-0)* [Action::](#page-168-1)*[getInstancesToDelete](#page-168-1)* [Action::](#page-169-0)*[getInstancesToSync](#page-169-0)* [Action::](#page-170-0)*[saveInstances](#page-170-0)* [Interface::Tablemovements](#page-170-1) [Action::](#page-170-2)*[getInstances](#page-170-2)* [Action::](#page-171-0)*[getTableDetails](#page-171-0)* [Interface::Taxes](#page-172-0) [Action::](#page-172-1)*[deleteInstances](#page-172-1)* [Action::](#page-173-0)*[getActiveInstances](#page-173-0)* [Action::](#page-174-0)*[getInstance](#page-174-0)* [Action::](#page-175-0)*[getInstances](#page-175-0)* [Action::](#page-175-1)*[getInstancesToDelete](#page-175-1)* [Action::](#page-176-0)*[getInstancesToSync](#page-176-0)* [Action::](#page-177-0)*[saveInstances](#page-177-0)* [Action::](#page-177-1)*[setFullSync](#page-177-1)* [Action::](#page-178-0)*[setInstancesAsInactive](#page-178-0) [Interface](#page-179-0)*[::Technicalcards](#page-179-0) [Action::](#page-179-1)*[deleteInstances](#page-179-1)* [Action::](#page-180-0)*[getInstance](#page-180-0)* [Action::](#page-181-0)*[getInstances](#page-181-0)* [Action::](#page-181-1)*[getInstancesToDelete](#page-181-1)* [Action::](#page-182-0)*[getInstancesToSync](#page-182-0)* [Action::](#page-183-0)*[saveInstances](#page-183-0) [Interface::](#page-183-1)*[Tellers](#page-183-1) [Action::](#page-183-2)*[deleteInstances](#page-183-2)* [Action::](#page-184-0)*[getInstance](#page-184-0)* [Action::](#page-185-0)*[getInstances](#page-185-0)* [Action::](#page-186-0)*[getInstancesToDelete](#page-186-0)* [Action::](#page-186-1)*[getInstancesToSync](#page-186-1)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 8/214

![](_page_7_Picture_8.jpeg)

![](_page_8_Picture_0.jpeg)

[Action::](#page-187-0)*[saveInstances](#page-187-0) [Interface::](#page-188-0)*[Timeregisters](#page-188-0) [Action::](#page-188-1)*[getInstance](#page-188-1)* [Action::](#page-189-0)*[getInstances](#page-189-0)* [Action::](#page-189-1)*[getInstancesToDelete](#page-189-1)* [Action::](#page-190-0)*[getInstancesToSync](#page-190-0) [Interface::](#page-191-0)*[Types](#page-191-0) [Action::](#page-191-1)*[deleteInstances](#page-191-1)* [Action::](#page-192-0)*[getInstance](#page-192-0)* [Action::](#page-192-1)*[getInstances](#page-192-1)* [Action::](#page-193-0)*[getInstancesToDelete](#page-193-0)* [Action::](#page-194-0)*[getInstancesToSync](#page-194-0)* [Action::](#page-195-0)*[saveInstances](#page-195-0) [Interface::Units](#page-195-1)* [Action::](#page-195-2)*[deleteInstances](#page-195-2)* [Action::](#page-196-0)*[getInstance](#page-196-0)* [Action::](#page-197-0)*[getInstances](#page-197-0)* [Action::](#page-198-0)*[getInstancesToDelete](#page-198-0)* [Action::](#page-198-1)*[getInstancesToSync](#page-198-1)* [Action::](#page-199-0)*[saveInstances](#page-199-0)* [Action::](#page-200-0)*[setFullSync](#page-200-0) [Interface::](#page-200-1)*[Versions](#page-200-1) [Action::](#page-200-2)*[getInstance](#page-200-2) [Interface::](#page-201-0)*[Warehouses](#page-201-0) [Action::](#page-201-1)*[deleteInstances](#page-201-1)* [Action::](#page-202-0)*[getInstance](#page-202-0)* [Action::](#page-203-0)*[getInstances](#page-203-0)* [Action::](#page-203-1)*[getInstancesToDelete](#page-203-1)* [Action::](#page-204-0)*[getInstancesToSync](#page-204-0)* [Action::](#page-205-0)*[saveInstances](#page-205-0) [Interface::](#page-205-1)*[Workingdocuments](#page-205-1) [Action::](#page-206-0)*[getInstance](#page-206-0)* [Action::](#page-206-1)*[getInstances](#page-206-1)* [Action::](#page-207-0)*[saveInstance](#page-207-0)* [Action::](#page-210-0)*[setInstanceAsNulled](#page-210-0) [Interface::](#page-211-0)*[Transferdocuments](#page-211-0) [Action::](#page-211-1)*[saveInstance](#page-211-1)* [Action::](#page-211-2)*[cancelInstance](#page-211-2) [Interface::](#page-212-0)*[Transportdocuments](#page-212-0)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 9/214

![](_page_9_Picture_0.jpeg)

[Action::](#page-213-0)*[saveInstance](#page-213-0)*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 10/214

![](_page_9_Picture_7.jpeg)

![](_page_9_Picture_8.jpeg)

![](_page_10_Picture_0.jpeg)

# <span id="page-10-0"></span>**Changes**

To improve this document readability we removed reference to Interfaces and Actions that were replaced by new ones when v2 was released - we will keep the last revision of the v2 documentation available but will not be getting any updates.

Change log for V2.0 and above was moved to an independent document entitled: ChangeLog-ZSAPI-v2.5-Rev1.0

# <span id="page-10-1"></span>**Introduction**

This document is intended to describe the procedures and requirements necessary to use the Zone Soft API - ZSAPI.

This document is intended for our customers who wish to develop solutions that allow integrating other services with our services using the various operations provided by our API.

# <span id="page-10-2"></span>**About the Zone Soft API - ZSAPI**

- ZSAPI provides a set of features that applications and services external to the Zone Soft ecosystem can use to interact with our applications and services.
- ZSAPI does not implement any of the business logic used by our applications. However, it must be borne in mind that the features available are developed and guided by the way our applications and services work and their needs.
- Applications that interact with the API are solely responsible for the control and management of the data they use and should always be developed taking into account that their actions will affect all other applications that use the same database.
- ZSAPI implements validations for data integrity and legal issues that may not be published in this documentation.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 11/214

![](_page_11_Picture_0.jpeg)

● In case of doubts or difficulties in integration, you can contact us exclusively by email api@zonesoft.org and you must take into account the Communication Guide for support requests to api@zonesoft.org (defined in this document). There is the possibility, through the email api@zonesoft.org, of being scheduled on time and through the availability of our services, conference calls or calls via hangouts to clarify doubts.

# <span id="page-11-0"></span>**Legal Note**

The User may not use the API without a record. User registration is required for use of all features.

Zone Soft will deal with the data provided by the User for the purpose of improving his service, future contact and presentation of proposals or services. This data is for the exclusive use of Zone Soft and will not be transmitted to third parties without your consent. Pursuant to Law no. 67/98 of 26 October, the right to access, rectify and delete the above personal data is guaranteed. Non-personal information collected by Zone Soft through our API, or by other means, can be used for statistical purposes, with the identity of Users always protected. If you do not want to authorize the processing of your personal data or want to make its change or deletion, you should send an e-mail to [api@zonesoft.org](mailto:api@zonesoft.org).

#### CHANGES TO THIS PRIVACY POLICY

Zone Soft may, from time to time, make changes to the Privacy Policy and these are always communicated to Registered Users. Users will be aware of any changes that Zone Soft may introduce via email or at the zonesoft.pt site.

# <span id="page-11-1"></span>**Terms Used in This Document**

**Request -** The request *http* itself. Used in this document as an entity (object).

**URL -** The address *URL* used in the *Request* - which is part of the *Request*.

**Response -** The response to the request *http* returned by the **API.** Used in this document as an entity (object).

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 12/214

![](_page_12_Picture_0.jpeg)

**StatusCode** - Element *Response*, contains the id of the Response's status.

**StatusMessage** - Element *Response*,contains the text message for the returned Response's status code*.*

**Content -** Element *Response*, contains information requested in the *Request*.

**POST -** A request *http* using the method *POST* from the protocol *http*.

Assuming the JSON Request:

{ "document":{ "id":0 } }

The elements *document* are examples of Request Root Element; *id* is not Root Element.

## <span id="page-12-0"></span>**Nomenclatures**

*delete* - If an action that gives a command to erase something, you should always have at beginning of the name. *delete* Ex: *deleteInstances*.

*save* - If it is an action that writes information in database, it should always contain in the beginning *save*. Ex. *saveInstances.*

*get* - If it is an action to read information to client, it should always contain at start *get*. Ex. *getInstances*.

# <span id="page-12-1"></span>**Requests**

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 13/214

![](_page_13_Picture_0.jpeg)

Service address (since December 2014):

https://api.zonesoft.org

The ZSAPI expects the following structure *URL* in each *Request* regardless of the type of client accessing

https://api.zonesoft.org/**vVersion\_number**/**interface\_name**/**action\_name**

#### such as:

https://api.zonesoft.org/**v3/**documents/getInstances

## where:

- **1. https://api.zonesoft.org/**  server address
- **2. v3/**  the version of ZSAPI intended to use **v must be lower case**
- **3. documents/**  *Interface* that will process the *Request*
- **4. getInstances**  the name of the Action within the *Interface* that will process the *Request*.

Only *POST Requests* are supported.

Any other type of *Request* originates Response *StatusCode:: ZSAPI\_BAD\_REQUEST 400*.

Only the following *HTTP CONTENT\_TYPE header* is supported:

● *application/json; charset = utf-8* 

It is mandatory to indicate the API version for each request through *URL* the *Request* and this should be the first parameter, just after the address *https* of the service - **v must be lower case**.

Example:

*curl -k* https://api.zonesoft.org/**v3/**products/getInstance

**Note**: The API version definition should be the first item just after the http service address as in the example above: https: //api.zonesoft.org/**v3/ - Failure to comply with this rule may result in a** *response* **different than expected; v must be lower case.**

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 14/214

![](_page_14_Picture_0.jpeg)

**Caution**: If the version is not defined in the *Request*, the *Response* may be different from what is expected.

## <span id="page-14-0"></span>**Responses**

Supported formats:

*● JSON*

In an ideal approach, the Client should convert *Response* to an object whose properties are *StatusCode, StatusMessage* and the *Content* object.

The client must analyze the *Response.SatusCode* before processing the *Response.Content*.

#### *Example 5 (pseudo-code):*

*if(Response.StatusCode === 400){* (an error occurred while processing the request) *}else{* (all okay, it can handle *Response.Content* - but it is advisable to check the value of *Response.Status* before processing *Response.Content) }*

#### <span id="page-14-1"></span>**Responses - Listings**

All *Requests* that originate listings as Answers are **limited by default to a maximum of 250 instances** of entity requested/returned. This limit can be changed in the *Request* itself for any value between [**1, 250]**.

Whenever a *Request* is made to obtain a list of instances, the list of instances will be provided inside the object *Response.Content* what will have a property with the lowercase singular name of the requested Interface. This property will be an *Array* that will contain the requested instances - There are however some exceptions properly identified.

All arguments presented in the table below may be defined for each *Request* for an Interface. To do this, they must be encapsulated in an entity with the lowercase and singular name of the ZSAPI Interface that will process the request.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 15/214

![](_page_15_Picture_0.jpeg)

**Note:** In *Requests* that originate listings it is mandatory to have a root element with the lowercase name of the *model\_entity* containing an instance is mandatory (even if empty) of the *model\_entity* - unless otherwise noted.

| Argument                 | Required | Type    | Defeito | Description                                                                                                                                                                         |
|--------------------------|----------|---------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| model_entity             | YES      | object  |         | Instance of model_entity                                                                                                                                                            |
| model_entity [limit]     | NO       | integer | 250     | Number of records to<br>obtain.                                                                                                                                                     |
| model_entity [offset]    | NO       | integer | 0       | Number of records from<br>which to get the listing.                                                                                                                                 |
| model_entity [order]     | NO       | string  | '''     | Order of listing,<br>must comply with the<br>following standard:<br>property_name[,property<br>_name1,property_name<br>2] order<br>Order can be one of the<br>following: ASC, DESC. |
| model_entity [group]     | NO       | string  | ''      | Properties to group.                                                                                                                                                                |
| model_entity [condition] | NO       | string  | ''      | Extra search criteria.                                                                                                                                                              |

#### Arguments available for *Request* listing:

#### Example of a *Curl Request* to the Interface *documents* - Entity to use *document* :

curl -k https://api.zonesoft.org/v3/**documents**/getInstances/ -H 'Content-type: application/json' -X POST -d '{"**document**":{"limit":100,"offset":150}}'

**Note:** the combination of arguments *limit* and *offset* allows navigation between applications listings to the same interface, like the *queries* SQL.

### **Responses status: ZSAPI\_UNPROCESSABLE\_ENTITY (422)**

Whenever a *Request* is made that returns a response with the status **ZSAPI\_UNPROCESSABLE\_ENTITY: 422**, a new \_**errors** property is added a to each instance with errors, indicating the validation errors encountered for that instance. The property **\_errors**, when set, returns a list (Array) where each element has the following structure:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 16/214

![](_page_16_Picture_0.jpeg)

{ "property": property\_name\_with\_error (string), "error": description\_of\_the\_found\_error (string) }

Example de *Response ZSAPI\_UNPROCESSABLE\_ENTITY*:

```
{"store":{
         (...)
         , _errors:[{
                   "property": "codigo",
                   "error": "Codigo must be an integer"
                   } ]
         (...)
         }
}
```
**Note:** In addition to the response codes described in each interface it is possible for ZSAPI to return the following response codes: **ZSAPI\_TO\_MANY\_REQUESTS: 429, ZSAPI\_INTERNAL\_SERVER\_ERROR: 500, ZSAPI\_NOT\_IMPLEMENTED: 501.** We advise that applications be prepared to handle all http response codes themselves.

# <span id="page-16-0"></span>**Communication Guide for support requests to api@zonesoft.org**

The support channel api@zonesoft.org exists to assist integrators in developing their solutions using ZSAPI. To better assist in the requests for support by the api@zonesoft.org channel, the following must be taken into account:

- The support team will always assume that the integrators have read the documentation.
- For the same subject should be kept the history of exchanged emails this way any member of the team will have more immediate access to all information exchanged on the subject addressed.
- The team does not know the solution that the integrator is implementing so the communication should be as clear as possible, keeping within the scope of the subject addressed and should not be based on assumptions.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 17/214

![](_page_16_Picture_15.jpeg)

![](_page_17_Picture_0.jpeg)

- Whenever the request for help/clarification a *request* concerns to the API must be included in the following elements the initial email (in addition to any other information they deem necessary):
	- request url including the ZSAPI version eg: *https://api.zonesoft.org/v3/produtos/getInstance*
	- copy *request* Sent.
	- copy of the *response in* case of doubt.
- Questions or inquiries about how to affect behaviors of our applications using ZSAPI (for example: which fields/values need to be affected/set to produce certain behaviors in our applications) can be forwarded to Zone Soft's global support team, as they will be more qualified for such clarifications.

# <span id="page-17-0"></span>**Conventions for Data Types**

| Data Type | Conventionated Format | Example             | Description        |
|-----------|-----------------------|---------------------|--------------------|
| date      | YYYY-MM-DD            | 2001-01-01          | Date ISO 8601      |
| datetime  | YYYY-MM-DD hh:mm:ss   | 2001-01-01 08:30:25 | Date/time ISO 8601 |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 18/214

![](_page_18_Picture_0.jpeg)

## <span id="page-18-0"></span>**Access**

ZSAPI is only available to Zone Soft Clients who are properly licensed for this purpose.

To access ZSAPI services all users are submitted to register in portal developers (**https://developer.zonesoft.org**)

After registering you have access to your "**client id**", "**app-key**" and "**app-secret**".

All incoming requests to our API must include the specified header including your signature.

```
 - Example JSON request with headers required
```

```
curl --location 'https://api.zonesoft.org/v3/breaks/getInstances' \
--header 'Content-Type: application/json' \
--header 'X-ZS-SIGNATURE: YOUR-X-ZS-SIGNATURE' \
--header 'X-ZS-CLIENT-ID: YOUR-X-ZS-CLIENT-ID' \
--header 'X-ZS-APP-KEY: YOUR-X-ZS-APP-KEY' \
--data '{
 "break": {
 "limit": "10"
 }
}'
```
**X-ZS-SIGNATURE** - signature your body with hmac256 with your "app-secret".

Example signature in php

hash\_hmac('SHA256', \$your-body, \$your-app-secret);

**X-ZS-CLIENT-ID** - your client id associated with a store and permissions the access **X-ZS-APP-KEY** - your "app-key"

These last two headers and your-app-secret can be obtained from developer.zonesoft.org

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 19/214

![](_page_18_Picture_19.jpeg)

![](_page_19_Picture_0.jpeg)

# <span id="page-19-0"></span>**Interfaces ZSAPI**

## <span id="page-19-1"></span>*Interface::***Breaks**

Interface responsible for processing all Requests concerning instances of: *break*.

Model Entity: *Break*

## <span id="page-19-2"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "break"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_19_Picture_11.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 20/214

![](_page_19_Picture_18.jpeg)

![](_page_20_Picture_0.jpeg)

|    |        | "posto": 0,<br>"precocompra": 0,<br>"precovenda": 0,<br>"qtd": 1, |
|----|--------|-------------------------------------------------------------------|
| () | }<br>] | "valor": 0,<br>"_errors": []                                      |

**Note**: See information about listings.

## <span id="page-20-0"></span>*Interface::***Cancellations**

Interface responsible for processing all Requests concerning instances of: *cancellation*.

Model Entity: *Cancellation*

#### <span id="page-20-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Responses:                          |                                                                                                                                                                             |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Response Code                       | Description                                                                                                                                                                 |
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "cancellation"<br>of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                               |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                          |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_20_Picture_11.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 21/214

![](_page_21_Picture_0.jpeg)

![](_page_21_Figure_1.jpeg)

**Note**: See information about listings.

# <span id="page-21-0"></span>*Interface::***Cards**

Interface responsible for processing all Requests concerning instances of: *card*.

## Model Entity: *Card*

## <span id="page-21-1"></span>**Action::***deleteInstances*

Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| card     | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Each instance inside the Array must obey the following structure:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 22/214

![](_page_21_Picture_16.jpeg)

![](_page_21_Picture_17.jpeg)

![](_page_22_Picture_0.jpeg)

| card [numero]               | YES | integer | Card ID. |
|-----------------------------|-----|---------|----------|
| Example request using JSON: |     |         |          |

```
{
 "card":[
        {"numero":11},
        {"numero":12}
 ]
}
```
### Responses:

| Response Code                                   | Description                                                                                                                                                                                                            |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All instances are returned in the Response inside the<br>attribute<br>"card"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                 |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                     |

### <span id="page-22-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument      | Required | Type    | Description |
|---------------|----------|---------|-------------|
| card [codigo] | YES      | integer | Card ID.    |

## Example request using JSON:

```
{
 "card":{ "codigo":2}
}
```
## Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 23/214

![](_page_23_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "card" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                              |

#### <span id="page-23-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                         |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "card"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_23_Picture_8.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 24/214

![](_page_24_Picture_0.jpeg)

| "maxgrupo": 0,                      |
|-------------------------------------|
| "zona": 0,                          |
| "serie": 0,                         |
| "perfil": 0,                        |
| "creditos": 0,                      |
| "gravacao": "",                     |
| "maxcredito": 12,                   |
| "lastupdate": "2016-04-11 10:05:11" |
| }, ()                               |

**Note**: See information about listings.

### <span id="page-24-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument          | Required | Type     | Description             |
|-------------------|----------|----------|-------------------------|
| card [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"card":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "card"<br>of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                       |

<span id="page-24-1"></span>

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 25/214

![](_page_24_Picture_16.jpeg)

![](_page_24_Picture_17.jpeg)

![](_page_25_Picture_0.jpeg)

{

}

### **Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument          | Required | Type     | Description             |
|-------------------|----------|----------|-------------------------|
| card [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"card":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                                         |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "card"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                    |
|-----------------------|
| "card": [             |
| {                     |
| "loja": 1,            |
| "numero": 1019,       |
| "cliente": 0,         |
| "saldo": 0,           |
| "estado": 0,          |
| "motivo": "stuff",    |
| "data": "1899-12-30", |
| "prepago": 1,         |
| "minimo": 0,          |
| "mingrupo": 0,        |
| "maximo": 0,          |
| "maxgrupo": 0,        |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 26/214

![](_page_26_Picture_0.jpeg)

| "zona": 0,                          |
|-------------------------------------|
| "serie": 0,                         |
| "perfil": 0,                        |
| "creditos": 0,                      |
| "gravacao": "",                     |
| "maxcredito": 0,                    |
| "lastupdate": "2017-01-30 14:56:22" |
| } ()                                |

**Note**: See information about listings.

## <span id="page-26-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| card     | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

<span id="page-26-1"></span>**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

![](_page_26_Picture_16.jpeg)

![](_page_27_Picture_0.jpeg)

## **Action::***setFullSync*

Mark all Model Entities to be synchronized.

| Responses: |
|------------|

| Response Code                        | Description                                                                                         |  |
|--------------------------------------|-----------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)           | In Response, an (empty) instance of type <model entity=""><br/>inside the attribute "card".</model> |  |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.     |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                  |  |

## <span id="page-27-0"></span>*Interface::***Cardsseries**

Interface responsible for processing all Requests concerning instances of card's series: *cardsseries*.

Model Entity: *Cardseries* 

## <span id="page-27-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument   | Required | Type  | Description                                                   |
|------------|----------|-------|---------------------------------------------------------------|
| cardseries | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| cardseries [codigo] | YES | integer | Cardseries ID. |
|---------------------|-----|---------|----------------|
|---------------------|-----|---------|----------------|

Example request using JSON:

{

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 28/214

![](_page_27_Picture_21.jpeg)

![](_page_27_Picture_22.jpeg)

![](_page_28_Picture_0.jpeg)

"cardseries":[ {"codigo":1}, {"codigo":2} ] }

#### Responses:

| Response Code                                   | Description                                                                                                                                                                                                                         |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "cardseries"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                  |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-28-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

## Arguments:

| Argument            | Required | Type    | Description    |
|---------------------|----------|---------|----------------|
| cardseries [codigo] | YES      | integer | Cardseries ID. |

### Example request using JSON:

| "codigo":2<br>}<br>} | {<br>"cardseries":{ |  |
|----------------------|---------------------|--|
|                      |                     |  |
|                      |                     |  |
|                      |                     |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 29/214

![](_page_28_Picture_17.jpeg)

![](_page_29_Picture_0.jpeg)

Responses:

| Response Code                       | Description                                                                                                                                                              |  |  |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|--|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "cardseries"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |  |  |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                    |  |  |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |  |  |

#### <span id="page-29-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                            |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "cardseries" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |

Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

(...) "cardseries":[ {"codigo":1,"descricao":"Serie 1",...}, {"codigo":2,"descricao":"Serie 2",...} ] (...)

**Note**: See information about listings.

## <span id="page-29-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

| Zone Soft - 2024 www.zonesoft.pt | ZSAPI v3 - Integration Manual, Jan 2024 |  | 30/214 |
|----------------------------------|-----------------------------------------|--|--------|
|                                  |                                         |  |        |
|                                  |                                         |  |        |

![](_page_30_Picture_0.jpeg)

{

}

### Arguments:

| Argument                | Required | Type     | Description             |
|-------------------------|----------|----------|-------------------------|
| cardseries [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"cardseries":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                                                            |  |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "cardseries" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                        |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |  |

## <span id="page-30-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument                | Required | Type     | Description             |
|-------------------------|----------|----------|-------------------------|
| cardseries [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

| {                                                      |
|--------------------------------------------------------|
| "cardseries":{"lastupdate": "2012-01-01 00:01:01.001"} |
| }                                                      |

## **Note**: See information about listings.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 31/214

![](_page_30_Picture_19.jpeg)

![](_page_30_Picture_20.jpeg)

![](_page_31_Picture_0.jpeg)

### Responses:

| Response Code                       | Description                                                                                                                                                            |  |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "cardseries" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                        |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |  |

#### <span id="page-31-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument   | Required | Type       | Description                                                   |
|------------|----------|------------|---------------------------------------------------------------|
| cardseries | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-31-1"></span>*Interface::***Cashflowmotives**

## <span id="page-31-2"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 32/214

![](_page_31_Picture_18.jpeg)

![](_page_31_Picture_19.jpeg)

![](_page_32_Picture_0.jpeg)

#### Arguments:

| Argument                | Required | Type    | Description        |
|-------------------------|----------|---------|--------------------|
| cashflowmotive [codigo] | YES      | integer | Cashflowmotive ID. |

#### Example request using JSON:

```
{
"cashflowmotive":{
         "codigo":1
         }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "cashflowmotive" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

#### **Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Responses:                          |                                                                                                                                                                           |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Response Code                       | Description                                                                                                                                                               |
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "cashflowmotive" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 33/214

![](_page_32_Picture_16.jpeg)

![](_page_32_Picture_17.jpeg)

![](_page_33_Picture_0.jpeg)

{

}

### <span id="page-33-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a date time greater than or equal to the value provided in the request.

#### Arguments:

| Argument                       | Required | Type     | Description             |
|--------------------------------|----------|----------|-------------------------|
| cashflowmotive<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"cashflowmotive":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "cashflowmotive" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_33_Picture_10.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 34/214

![](_page_34_Picture_0.jpeg)

| () |
|----|
|----|

**Note**: See information about listings.

## <span id="page-34-0"></span>*Interface::***Cashoutflows**

#### <span id="page-34-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                            |  |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "cardseries" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                          |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                                                                                                 |
|----------------------------------------------------------------------------------------------------|
| "cashoutflow":[                                                                                    |
| {"loja":"5","caixa":"5", "data":null,"valor":null, "descricao":null, "empid":null, "empnome":null, |
| "datahora":"2022-11-2810:08:33","idcx":"374","numero":"0","doc":"","serie":"",                     |
| "produto":"0","codigo_motivo":null,"lastupdate":"2022-11-2810:59:05.008",                          |
| "saidascaixacol":null, "saidascaixacol1":null}                                                     |
| ]                                                                                                  |
| ()                                                                                                 |

## <span id="page-34-2"></span>*Interface::***Categories**

Interface responsible for processing all Requests concerning instances of product's categories: *category*.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 35/214

![](_page_35_Picture_0.jpeg)

## Model Entity: *Category*

## Related Model Entities: *Subcategory*

## <span id="page-35-0"></span>**Action::***deleteInstances*

Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| category | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Cada instância *Family* dentro do Array deve obedecer à seguinte estrutura:

| category [codigo] | YES | integer | Category ID. |
|-------------------|-----|---------|--------------|
|-------------------|-----|---------|--------------|

| Example request using JSON:                               |
|-----------------------------------------------------------|
| {<br>"category":[<br>{"codigo":11},<br>{"codigo":12}<br>] |
| }                                                         |

## Responses:

| Response Code                                   | Description                                                                                                                                                                                                          |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All instances are returned in the Response inside the<br>attribute "category" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                               |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 36/214

![](_page_35_Picture_17.jpeg)

![](_page_35_Picture_18.jpeg)

![](_page_36_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

**Note**: Só podem ser removidos instâncias da Model Entity que não estejam associados a transações e que não tenham subfamílias associadas a transações.

## <span id="page-36-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument          | Required | Type    | Description |
|-------------------|----------|---------|-------------|
| category [codigo] | YES      | integer | Category ID |

Example request using JSON:

```
{
 "category":{
         "codigo":2
         }
}
```
Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"category"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## <span id="page-36-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 37/214

![](_page_37_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                             |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "category"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
 "category": [ {
 "codigo": 1,
 "descricao": "Cafés",
 "loja": 1,
 "subcategories": [
 {
 "codigo": 5,
 "descricao": "cafe",
 "categoria": 1,
 "sync": 0,
 "lastupdate": "2016-04-11 10:53:55"
 }
 ],
 "lastupdate": "2016-09-28 17:03:23"
 } ]
(...)
```
**Note**: See information about listings.

## <span id="page-37-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| category [lastupdate] | YES      | datetime | Verification Timestamp. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 38/214

![](_page_37_Picture_14.jpeg)

![](_page_38_Picture_0.jpeg)

{

}

## Example request using JSON:

"category":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                               |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "category" of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                        |

### <span id="page-38-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| category [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"category":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                      | Description                                                                                                                                                             |  |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)         | Instances are returned in the Response inside the<br>attribute "category"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204) | No instances of this Model Entity were found to<br>synchronize.                                                                                                         |  |

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 39/214

![](_page_38_Picture_18.jpeg)

![](_page_38_Picture_19.jpeg)

![](_page_39_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                                  |
|-------------------------------------|
| "category": [                       |
| {                                   |
| "codigo": 914,                      |
| "descricao": "Sem Categoria",       |
| "loja": 1,                          |
| "subcategories": "",                |
| "lastupdate": "2016-10-07 09:41:16" |
| }                                   |
| ()                                  |

**Note**: See information about listings.

## <span id="page-39-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| category | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 40/214

![](_page_39_Picture_18.jpeg)

![](_page_39_Picture_19.jpeg)

![](_page_40_Picture_0.jpeg)

## <span id="page-40-0"></span>**Action::***setFullSync*

Mark all Model Entities to be synchronized.

| Responses: |
|------------|
|------------|

| Response Code                        | Description                                                                                             |
|--------------------------------------|---------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In Response, an (empty) instance of type <model entity=""><br/>inside the attribute "category".</model> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.         |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                      |

## <span id="page-40-1"></span>*Interface::***Characteristics**

Interface responsible for processing all Requests concerning instances of product's characteristics: *characteristic*.

#### Model Entity: *Characteristic*

### <span id="page-40-2"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument       | Required | Type  | Description                                                   |
|----------------|----------|-------|---------------------------------------------------------------|
| characteristic | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| characteristic [id] | YES | integer | Characteristic ID. |
|---------------------|-----|---------|--------------------|
|---------------------|-----|---------|--------------------|

Example request using JSON:

{ "characteristic":[

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 41/214

![](_page_40_Picture_21.jpeg)

![](_page_41_Picture_0.jpeg)

}

{"id":1}, {"id":2} ]

Responses:

| Response Code                                   | Description                                                                                                                                                                                                                                 |  |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"characteristic"<br>of type<br>Array <model entity=""> - see document for the model entity<br/>structure.</model> |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                                      |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                          |  |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-41-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument            | Required | Type    | Description        |
|---------------------|----------|---------|--------------------|
| characteristic [id] | YES      | integer | Characteristic ID. |

### Example request using JSON:

| {<br>"characteristic":{ |  |  |
|-------------------------|--|--|
| "id":2                  |  |  |
| }<br>}                  |  |  |
|                         |  |  |

Responses:

| Response Code | Description |
|---------------|-------------|
|---------------|-------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 42/214

![](_page_42_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "characteristic" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

#### <span id="page-42-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "characteristic" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                 |                                                                           |
|--------------------|---------------------------------------------------------------------------|
| "characteristic":[ |                                                                           |
|                    | {"id":1,"valor":"Cor","ativo":0},<br>{"id":2,"nome":"Tamanhos","ativo":1} |
| ]<br>()            |                                                                           |

#### **Note**: See information about listings.

## <span id="page-42-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 43/214

![](_page_42_Picture_18.jpeg)

![](_page_43_Picture_0.jpeg)

{

}

#### Arguments:

| Argument                       | Required | Type     | Description             |
|--------------------------------|----------|----------|-------------------------|
| characteristic<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"characteristic":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "characteristic" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

## <span id="page-43-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument                       | Required | Type     | Description             |
|--------------------------------|----------|----------|-------------------------|
| characteristic<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"characteristic":{"lastupdate": "2012-01-01 00:01:01.001"}

### **Note**: See information about listings.

Responses:

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 44/214

![](_page_43_Picture_20.jpeg)

![](_page_43_Picture_21.jpeg)

![](_page_44_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                                |  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "characteristic" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |  |

#### <span id="page-44-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument       | Required | Type       | Description                                                   |
|----------------|----------|------------|---------------------------------------------------------------|
| characteristic | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-44-1"></span>*Interface::***Clients**

Interface responsible for processing all Requests concerning instances of: *client*.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 45/214

![](_page_44_Picture_16.jpeg)

![](_page_44_Picture_17.jpeg)

![](_page_45_Picture_0.jpeg)

## Model Entity: *Client* Related Model Entities: *Addresses*

## <span id="page-45-0"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| client   | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| client [codigo] | YES | integer | ID do cliente. |
|-----------------|-----|---------|----------------|
|-----------------|-----|---------|----------------|

#### Example request using JSON:

```
{
"client":[
          {"codigo":11},
          {"codigo":12}
          ]
}
```
## Responses:

| Response Code                                   | Description                                                                                                                                                                                                                |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "client" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                         |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 46/214

![](_page_45_Picture_18.jpeg)

![](_page_45_Picture_19.jpeg)

![](_page_46_Picture_0.jpeg)

## <span id="page-46-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument        | Required | Type    | Description |
|-----------------|----------|---------|-------------|
| client [codigo] | YES      | integer | Client ID.  |

Example request using JSON:

{ "client":{ "codigo":2 } }

## Responses:

| Response Code                       | Description                                                                                                                                                       |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "client" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                |

## <span id="page-46-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

## Responses:

| Response Code              | Description                                                                                                                                                           |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | Instances are returned in the Response inside the<br>attribute "client"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 47/214

![](_page_46_Picture_19.jpeg)

![](_page_46_Picture_20.jpeg)

![](_page_47_Picture_0.jpeg)

| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found. |
|-------------------------------------|-----------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                            |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"client":[ |                                                                                                                 |
|------------------|-----------------------------------------------------------------------------------------------------------------|
|                  | {"codigo":12,"nome":"André Schneider","morada":"",()},<br>{"codigo":12,"nome":"André Schneider","morada":"",()} |
| ]<br>()          |                                                                                                                 |

**Note**: See information about listings.

## <span id="page-47-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

### Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| client [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

```
"client":{"lastupdate": "2012-01-01 00:01:01.001"}
```
### Responses:

| Response Code                       | Description                                                                                                                                                              |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute<br>"client"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                          |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 48/214

![](_page_47_Picture_18.jpeg)

![](_page_47_Picture_19.jpeg)

![](_page_48_Picture_0.jpeg)

{

}

## <span id="page-48-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

## Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| client [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| "client":{"lastupdate": "2012-01-01 00:01:01.001"} |
|----------------------------------------------------|
|----------------------------------------------------|

#### **Note**: See information about listings.

## Responses:

| Response Code                       | Description                                                                                                                                                           |  |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "client"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                       |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |  |

### <span id="page-48-1"></span>**Action::***saveInstances*

## Processes an Array of instances of the Model Entity to be inserted/updated in the database

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| client   | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 49/214

![](_page_48_Picture_20.jpeg)

![](_page_48_Picture_21.jpeg)

![](_page_49_Picture_0.jpeg)

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

**Note**: Only instances with *client.codigo > 1* are accepted as *client.codigo = 0 and client.codigo = 1* are system reserved instances.

#### <span id="page-49-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

#### Responses:

| Response Code                        | Description                                                                                               |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "client".</model<br> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.           |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                        |

#### <span id="page-49-1"></span>**Action::***setInstancesAsInactive*

Processa uma lista (*Array*) de instâncias da Model Entity para serem marcados como inativos na base de dados.

### Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| client   | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

### Each instance inside the Array must obey the following structure:

| client [codigo] | YES | integer | Client ID. |
|-----------------|-----|---------|------------|
|-----------------|-----|---------|------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 50/214

![](_page_49_Picture_20.jpeg)

![](_page_49_Picture_21.jpeg)

![](_page_50_Picture_0.jpeg)

#### Example request using JSON:

| {              |  |
|----------------|--|
| "client":[     |  |
| {"codigo":11}, |  |
| {"codigo":12}  |  |
| ]              |  |
| }              |  |

| Responses:                                      |                                                                                                                                                                                                                                                                                                        |  |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Response Code                                   | Description                                                                                                                                                                                                                                                                                            |  |
| StatusCode::ZSAPI_OK (200)                      | Instances have been successfully processed.<br>All request instances are returned in the Response<br>inside the attribute "client" of type Array <model entity=""><br/>- see document for the model entity structure.</model>                                                                          |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | Ocorreu um erro ao tentar processar pelo menos uma<br>das instâncias.<br>A(s) instância(s) com erro nsão retornadas na Response<br>inside the attribute "client" of type Array <model entity=""><br/>- see document for the model entity structure.<br/>You should check the received message.</model> |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                                                                                     |  |

## <span id="page-50-0"></span>*Interface::***Couverts**

Interface responsible for processing all Requests concerning instances of *couverts*.

Model Entity: *Couvert* 

Related Model Entities: *Couvertzone*

## <span id="page-50-1"></span>**Action::***deleteInstances*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 51/214

![](_page_50_Picture_15.jpeg)

![](_page_51_Picture_0.jpeg)

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| couvert  | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| couvert [codigo]<br>YES |  | integer | Couvert ID. |
|-------------------------|--|---------|-------------|
|-------------------------|--|---------|-------------|

Example request using JSON:

```
{
"couvert":[
          {"codigo":1},
          {"codigo":2}
          ]
}
```
Responses:

| Response Code                                   | Description                                                                                                                                                                                                                         |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"couvert"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                  |

**Note:** Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-51-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 52/214

![](_page_51_Picture_18.jpeg)

![](_page_51_Picture_19.jpeg)

![](_page_52_Picture_0.jpeg)

## Arguments:

| Argument         | Required | Type    | Description |
|------------------|----------|---------|-------------|
| couvert [codigo] | YES      | integer | Couvert ID. |

#### Example request using JSON:

```
{
"couvert":{
          "codigo":2
          }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                              |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"couvert"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                    |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |

#### <span id="page-52-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Responses: |
|------------|
|------------|

| Response Code                       | Description                                                                                                                                                            |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "couvert"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 53/214

![](_page_52_Picture_17.jpeg)

![](_page_52_Picture_18.jpeg)

![](_page_53_Picture_0.jpeg)

| Example of response in JSON StatusCode::ZSAPI_OK<br>(200): |                                                                                                      |  |
|------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--|
| ()<br>"couvert":[                                          | {"codigo":1,"descricao":"Entrada Azeitonas e Queijo",()},<br>{"codigo":2,"descricao":"Azeitonas",()} |  |
| ]<br>()                                                    |                                                                                                      |  |

**Note**: See information about listings.

#### <span id="page-53-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument             | Required | Type     | Description             |
|----------------------|----------|----------|-------------------------|
| couvert [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"couvert":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                                         |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "couvert" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                  |

## <span id="page-53-1"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 54/214

![](_page_54_Picture_0.jpeg)

## Arguments:

| Argument             | Required | Type     | Description             |
|----------------------|----------|----------|-------------------------|
| couvert [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

```
{
        "couvert":{"lastupdate": "2012-01-01 00:01:01.001"}
}
```
#### **Note**: See information about listings.

## Responses:

| Response Code                                                                                                                                                                                        | Description                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)<br>Instances are returned in the Response inside the<br>attribute "couvert"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |                                                                 |
| StatusCode::ZSAPI_NO_CONTENT (204)                                                                                                                                                                   | No instances of this Model Entity were found to<br>synchronize. |
| StatusCode::ZSAPI_BAD_REQUEST (400)                                                                                                                                                                  | Request malformed.                                              |

## <span id="page-54-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| couvert  | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

### Responses:

| Response Code                                   | Description                                                                   |
|-------------------------------------------------|-------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                   |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 55/214

![](_page_54_Picture_19.jpeg)

![](_page_54_Picture_20.jpeg)

![](_page_55_Picture_0.jpeg)

|                                     | The instance(s) with error were not saved.<br>You should check the received message. |
|-------------------------------------|--------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                   |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-55-0"></span>*Interface::***Discounttickets**

Interface responsible for processing all Requests concerning instances of the types of payments options available: *discounttickets*.

## Model Entities: *Discountticket*

#### <span id="page-55-1"></span>**Action::***getInstance*

Returns the requested Model Entity instance. Arguments:

| Argument               | Required | Type   | Description        |
|------------------------|----------|--------|--------------------|
| discountticket[numero] | YES      | string | Discountticket ID. |

## Example request using JSON:

```
{
"discountticket":{
         "numero":"1111.1"
         }
}
```
### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "discountticket" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 56/214

![](_page_55_Picture_18.jpeg)

![](_page_55_Picture_19.jpeg)

![](_page_56_Picture_0.jpeg)

## <span id="page-56-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "discountticket" of type Array <model entity="">-<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"discountticket":[
                 {"client":null,"data":"2018-03-10","datafim":"2019-03-10","descontado":0,...},
                 {"client":null,"data":"2019-01-04","datafim":"2020-01-04","descontado":0,...},
        ]
(...)
```
**Note**: See information about listings.

## <span id="page-56-1"></span>*Interface::***Documents**

Interface responsible for processing all Requests concerning instances of: *document*.

Model Entity: *Document*

Related Model Entities: *Sale, Store, PaymentDoc, Counterbalance*

<span id="page-56-2"></span>**Action::***getCounterBalancesInstancesFromDocument*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 57/214

![](_page_56_Picture_20.jpeg)

![](_page_57_Picture_0.jpeg)

Returns a list (*Array*) containing all instances of the entity **CounterBalance** for a Document. See Model Entity Structure: **CounterBalance**.

Arguments:

| Argument          | Required | Type       | Description                                          |
|-------------------|----------|------------|------------------------------------------------------|
| document [doc]    | YES      | string(2)  | The document type ID.                                |
| document [serie]  | YES      | string(20) | The ID of the document<br>series.                    |
| document [numero] | YES      | integer    | The document number in<br>for given document series. |

#### Example request using JSON:

```
{
"document":{
        "numero":"1","doc":"RC","serie":"1L111025"
        }
}
```
Responses:

| Response Code                       | Description                                                                                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "counterbalance" of type Array <model entity=""><br/>- see document on entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances were found.                                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                              |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"counterbalance":[
         {"rc":1,"rcSerie":"L1SAWT62",(...)},
         {"rc":1,"rcSerie":"L1SAWT62",(...)}
         ]
}
(...)
```
## <span id="page-57-0"></span>**Action::***getDocumentsHeaders*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 58/214

![](_page_57_Picture_17.jpeg)

![](_page_58_Picture_0.jpeg)

Returns a list (Array) of instances Model Entity with only the documents' headers - no related entities.

Arguments: Optional to use the arguments for the listings.

Responses: **Response Code Description StatusCode::***ZSAPI\_OK* **(200)** Documents are returned in the Response inside the attribute "*document*" of type *Array<Model Entity>*. - see document on the structure of the entity. **StatusCode::***ZSAPI\_NO\_CONTENT* **(204)** No instances of this Model Entity were found. **StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"document":[ |                                                |
|--------------------|------------------------------------------------|
| ]                  | {"numero":"1","doc":"RC","serie":"1L111025"},  |
| ()                 | {"numero":"122","doc":"FA","serie":"1L111025"} |

**Note**: See information about listings.

## <span id="page-58-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

| Arguments:        |          |            |                                                      |
|-------------------|----------|------------|------------------------------------------------------|
| Argument          | Required | Type       | Description                                          |
| document [doc]    | YES      | string(2)  | The document type ID.                                |
| document [serie]  | YES      | string(20) | The ID of the document<br>series.                    |
| document [numero] | YES      | integer    | The document number in<br>for given document series. |

Example request using JSON:

{

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 59/214

![](_page_58_Picture_16.jpeg)

![](_page_58_Picture_17.jpeg)

![](_page_59_Picture_0.jpeg)

```
"document":{
        "numero":"1","doc":"AD","serie":"1L111025"
        }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"document"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

#### <span id="page-59-0"></span>**Action::***getInstances*

Returns a list (Array) of complete instances (with their dependent entities) of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

## Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "document" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"document":[ |                                                                                                 |
|--------------------|-------------------------------------------------------------------------------------------------|
| ]                  | {"numero":"1","doc":"RC","serie":"1L111025"},<br>{"numero":"122","doc":"FA","serie":"1L111025"} |
| ()                 |                                                                                                 |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 60/214

![](_page_60_Picture_0.jpeg)

**Note**: See information about listings.

## <span id="page-60-0"></span>**Action::***getPaymentDocInstancesFromDocument*

Returns a list (*Array*) containing all instances of the entity **PaymentDoc** for a document whose payment type is 9 - multiple payments.

See Model Entity Structure - **PaymentDoc**.

Arguments:

| Argument          | Required | Type       | Description                                          |
|-------------------|----------|------------|------------------------------------------------------|
| document [doc]    | YES      | string(2)  | The document type ID.                                |
| document [serie]  | YES      | string(20) | The ID of the document<br>series.                    |
| document [numero] | YES      | integer    | The document number in<br>for given document series. |

## Example request using JSON:

```
{
"document":{
        "numero":"1","doc":"AD","serie":"1L111025"
        }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                 |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "paymentdoc" of type Array <paymentdoc> -<br/>see document on entity structure.</paymentdoc> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No Payment registries were found for the given<br>document.                                                                                                 |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                          |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_60_Picture_12.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 61/214

![](_page_60_Picture_18.jpeg)

![](_page_60_Picture_19.jpeg)

![](_page_61_Picture_0.jpeg)

```
{"numero":1,"doc":"FA","serie":"L1SAWT62","tipo":1,(...)},
                 {"numero":1,"doc":"FA","serie":"L1SAWT62","tipo":2,(...)}
                 ]
        }
(...)
```
## <span id="page-61-0"></span>**Action::***saveATCode*

Allows to save the code returned by the Portuguese Financial Authority to an instance of the Entity Model.

### Arguments:

| Argument                      | Required | Type       | Description                                                                                          |
|-------------------------------|----------|------------|------------------------------------------------------------------------------------------------------|
| document [doc]                | YES      | string(2)  | The document type ID.                                                                                |
| document [serie]              | YES      | string(20) | The ID of the document<br>series.                                                                    |
| document [numero]             | YES      | integer    | The document number in<br>for given document series.                                                 |
| document [ATDocCodeID]        | YES      | string     | Código fornecido pela AT.                                                                            |
| document<br>[ATDocCodeSource] | YES      | string(2)  | One of the following values<br>M - if entered manually;<br>P - if it was registered<br>automatically |

### Example request using JSON:

```
{
"document":{
       "numero":"1","doc":"AD","serie":"1L111025","ATDocCodeID":"EA12131DS","ATDocCodeSource
       ID":"P"
       }
}
```
## Responses:

| Response Code              | Description                                                                                                                                                                |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | The instance of the Document Voided in Response is<br>returned inside the attribute "document" of type <model<br>Entity&gt; - see document on entity structure.</model<br> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 62/214

![](_page_61_Picture_15.jpeg)

![](_page_61_Picture_16.jpeg)

![](_page_62_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY | There was an error canceling the Document. |
|----------------------------------------|--------------------------------------------|
| (422)                                  | You should check the received message.     |
| StatusCode::ZSAPI_BAD_REQUEST (400)    | Request malformed.                         |

#### <span id="page-62-0"></span>**Action::***saveATTransportInstance*

Allows you to use ZSAPI to communicate a transport document to the AT. If the document is successfully communicated it will be processed to be stored in the database.

#### Arguments:

| Argument | Required | Type        | Description                                                    |
|----------|----------|-------------|----------------------------------------------------------------|
| document | YES      | JSON object | A JSON Object instance of<br>type <entitymodel>.</entitymodel> |

#### Responses:

| Response Code                                   | Description                                                                                                                                                                                                     |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (201)                      | The instance was successfully processed. You should<br>check the response code to act accordingly.<br>An instance of ATResponse will be returned - you should<br>see the Model Entity structure for ATResponse. |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | The instance received is not valid.<br>You should check the received message.                                                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                              |

**Note**: Each instance to be processed must conform to the complete structure of the Model Entity.

## <span id="page-62-1"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

#### **Note:**

For instances of the Model Entity from other certified softwares, the property **ATDocCodeSource** will have its value changed to **'I'** (capital i) and property **hashcontrol2** must be populated with the source software certification number and the hash version number according to the legislation. The property **hash** should contain the

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 63/214

![](_page_62_Picture_18.jpeg)

![](_page_62_Picture_19.jpeg)

![](_page_63_Picture_0.jpeg)

hash generated by the original software**.** Both **hash** and **hashcontrol2** properties are required when the document to be integrated is reported in SAFT (model required for communications with Portuguese financial authority), documents of type 'FA', 'FS', 'FT', 'GT', ' GR ',' TA ',' GD ',' CM ',' RC '.

Arguments:

| Argument | Required | Type                | Description                                                   |
|----------|----------|---------------------|---------------------------------------------------------------|
| document | YES      | array   json object | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | All instances were saved successfully.                                                                                                                                                                                                                                                                |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one<br>instance<br>or<br>one<br>of<br>its<br>Related<br>Entities<br>(Sales,<br>PaymentDocs, CounterBalances).<br>The failed instance (s) - including its Related Entities -<br>have not been recorded.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                                                                                    |

#### **Notes**:

1. Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## **2.When sending documents of type CFA, CFT, CFS, CVD, CTK, CNC they will be replaced, if they already exist**

## <span id="page-63-0"></span>**Action::***setInstanceAsNulled*

Permite anular uma instância da Model Entity.

## Arguments:

| Argument         | Required | Type       | Description                       |
|------------------|----------|------------|-----------------------------------|
| document [doc]   | YES      | string(2)  | The document type ID.             |
| document [serie] | YES      | string(20) | The ID of the document<br>series. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 64/214

![](_page_63_Picture_18.jpeg)

![](_page_63_Picture_19.jpeg)

![](_page_64_Picture_0.jpeg)

| document [numero]            | YES | integer  | The document number in<br>for given document series. |
|------------------------------|-----|----------|------------------------------------------------------|
| document [empanulado]        | YES | integer  | Operator ID that nullified<br>the document.          |
| document [descanulado]       | YES | string   | Reason<br>why<br>document<br>was nullified.          |
| document<br>[data_alteracao] | YES | datetime | Date the document was<br>nullified.                  |

#### Example request using JSON:

```
{
"document":{
       "numero":"1","doc":"AD","serie":"1L111025","empanulado":12,"descanulado":"Devolução do
       Cliente"
       }
}
```
#### Responses:

| Response Code                                   | Description                                                                                                                                                                   |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | The instance of the Nulled Document in the Response is<br>returned under the attribute "document" of type <model<br>Entity&gt; - see document on entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error canceling the Document.<br>You should check the received message.                                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                            |

## <span id="page-64-0"></span>*Interface::***Exemptionreasons**

Interface responsible for processing all Requests relative to tax exemption reasons: *exemptionreason*.

Model Entity: *Exemptionreason*

<span id="page-64-1"></span>**Action::***deleteInstances*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 65/214

![](_page_65_Picture_0.jpeg)

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument        | Required | Type       | Description                                                   |
|-----------------|----------|------------|---------------------------------------------------------------|
| exemptionreason | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| exemptionreason<br>YES<br>[codigo] | integer | Exemptionreason ID. |
|------------------------------------|---------|---------------------|
|------------------------------------|---------|---------------------|

Example request using JSON:

```
{
"exemptionreason":[
         {"codigo":'M01'},
         {"codigo":'M02'}
         ]
}
```
Responses:

| Response Code                                   | Description                                                                                                                                                                                                                                  |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"exemptionreason"<br>of type<br>Array <model entity=""> - see document for the model entity<br/>structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                           |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

## <span id="page-65-0"></span>**Action::***getInstance*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 66/214

![](_page_65_Picture_17.jpeg)

![](_page_65_Picture_18.jpeg)

![](_page_66_Picture_0.jpeg)

## Returns the requested Model Entity instance.

Arguments:

| Argument                    | Required | Type    | Description         |
|-----------------------------|----------|---------|---------------------|
| exemptionreason<br>[codigo] | YES      | integer | Exemptio reason ID. |

Example request using JSON:

```
{
"exemptionreason":{
         "codigo":2
         }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                                   |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "exemptionreason"<br>of type <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                            |

## <span id="page-66-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

### Responses:

| Response Code                      | Description                                                                                                                                                                      |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)         | Instances are returned in the Response inside the<br>attribute "exemptionreason"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_NO_CONTENT (204) | No instances of this Model Entity were found.                                                                                                                                    |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 67/214

![](_page_66_Picture_18.jpeg)

![](_page_66_Picture_19.jpeg)

![](_page_67_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"exemptionreason":[ |                                                                                   |
|---------------------------|-----------------------------------------------------------------------------------|
| ]                         | {"codigo":1,"descricao":"Loja Amadora"},<br>{"codigo":2,"descricao":"Loja Braga"} |
| ()                        |                                                                                   |

**Note**: See information about listings.

## <span id="page-67-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument                        | Required | Type     | Description             |
|---------------------------------|----------|----------|-------------------------|
| exemptionreason<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

```
{
        "exemptionreason":{"lastupdate": "2012-01-01 00:01:01.001"}
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                                      |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "exemptionreason"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                                  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                               |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 68/214

![](_page_67_Picture_19.jpeg)

![](_page_67_Picture_20.jpeg)

![](_page_68_Picture_0.jpeg)

{

}

## <span id="page-68-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

### Arguments:

| Argument                        | Required | Type     | Description             |
|---------------------------------|----------|----------|-------------------------|
| exemptionreason<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"exemptionreason":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                         |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "exemptionreason"<br>of type Array - see<br>document for the model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                  |

**Note**: See information about listings.

#### <span id="page-68-1"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument        | Required | Type       | Description                                                   |
|-----------------|----------|------------|---------------------------------------------------------------|
| exemptionreason | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 69/214

![](_page_68_Picture_20.jpeg)

![](_page_68_Picture_21.jpeg)

![](_page_69_Picture_0.jpeg)

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

#### <span id="page-69-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

| Responses: |  |
|------------|--|
|            |  |

| Response Code                        | Description                                                                                                        |  |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "exemptionreason".</model<br> |  |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                    |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                                 |  |

## <span id="page-69-1"></span>*Interface::***Families**

Interface responsible for processing all Requests concerning instances of product's families - *family*.

Model Entity: *Family* 

Related Model Entities: *SubFamily* 

## <span id="page-69-2"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 70/214

![](_page_70_Picture_0.jpeg)

## Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| group    | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Each instance inside the Array must obey the following structure:

| group [codigo]<br>YES | integer | Group ID. |
|-----------------------|---------|-----------|
|-----------------------|---------|-----------|

#### Example request using JSON:

![](_page_70_Figure_6.jpeg)

## Responses:

| Response Code                                   | Description                                                                                                                                                                                                               |  |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "group" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                    |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                        |  |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

## <span id="page-70-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 71/214 Arguments: **Argument Required Type Description**

![](_page_71_Picture_0.jpeg)

}

| family [codigo]             | YES | integer | Family ID. |  |
|-----------------------------|-----|---------|------------|--|
| Example request using JSON: |     |         |            |  |
| {<br>"family":{             |     |         |            |  |

Responses:

"codigo":2

}

| Response Code                       | Description                                                                                                                                                       |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "family" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                |

#### <span id="page-71-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "family"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 72/214

![](_page_72_Picture_0.jpeg)

| ()         |                                                                                                                                                       |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| "family":[ |                                                                                                                                                       |
|            | {"codigo":1,"descricao":"Entradas","frontoffice":1,"posicaofront":100,"posicaoprint":1,"fu<br>ndo":1,"letra":1,"subfamilias":[{subfam1}, {subfam2}]}, |
|            | {"codigo":2"descricao":"Acompanhamentos","frontoffice":1,"posicaofront":102,"posicaop<br>rint":12,"fundo":1,"letra":1,}                               |
| ]<br>()    |                                                                                                                                                       |

**Note**: See information about listings.

### <span id="page-72-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

#### Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| family [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

{ }

"family":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "family"<br>of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                         |

## <span id="page-72-1"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 73/214

![](_page_72_Picture_19.jpeg)

![](_page_72_Picture_20.jpeg)

![](_page_73_Picture_0.jpeg)

## Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| family [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { |                                                    |  |
|---|----------------------------------------------------|--|
|   | "family":{"lastupdate": "2012-01-01 00:01:01.001"} |  |
| } |                                                    |  |

### Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "family"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"family":[ |                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
|                  | {"codigo":1,"descricao":"Entradas","frontoffice":1,"posicaofront":100,"posicaoprint":1,"fu                                                     |
|                  | ndo":1,"letra":1,},<br>{"codigo":2"descricao":"Acompanhamentos","frontoffice":1,"posicaofront":102,"posicaop<br>rint":12,"fundo":1,"letra":1,} |
| ]<br>()          |                                                                                                                                                |

**Note**: See information about listings.

## <span id="page-73-0"></span> **Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 74/214

![](_page_73_Picture_19.jpeg)

![](_page_74_Picture_0.jpeg)

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| family   | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

#### <span id="page-74-0"></span>**Action::***setFullSync*

Mark all Model Entities to be synchronized.

#### Responses:

| Response Code                        | Description                                                                                           |
|--------------------------------------|-------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In Response, an (empty) instance of type <model entity=""><br/>inside the attribute "family".</model> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.       |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                    |

## <span id="page-74-1"></span>*Interface::***Groups**

Interface responsible for processing all Requests concerning instances of product's groups - *groups*.

## Model Entities: *Group*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 75/214

![](_page_74_Picture_18.jpeg)

![](_page_75_Picture_0.jpeg)

## <span id="page-75-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument       | Required | Type    | Description |
|----------------|----------|---------|-------------|
| group [codigo] | YES      | integer | Group ID.   |

## Example request using JSON:

![](_page_75_Figure_6.jpeg)

## Responses:

| Response Code                       | Description                                                                                                                                                      |  |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "group" of type <model entity=""> - see document<br/>for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                               |  |

## <span id="page-75-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 76/214

![](_page_76_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "group"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"group":[ |                                                                             |
|-----------------|-----------------------------------------------------------------------------|
|                 | {"codigo":1,"descricao":"Grupo 1",},<br>{"codigo":2,"descricao":"Grupo 2",} |
| ]<br>()         |                                                                             |

**Note**: See information about listings.

#### <span id="page-76-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

#### Arguments:

| Argument           | Required | Type     | Description             |
|--------------------|----------|----------|-------------------------|
| group [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

{ }

"group":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code              | Description                                                                                                                                                             |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | Instances are returned in the Response inside the<br>attribute<br>"group"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 77/214

![](_page_76_Picture_19.jpeg)

![](_page_76_Picture_20.jpeg)

![](_page_77_Picture_0.jpeg)

| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database. |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                              |  |

#### <span id="page-77-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument           | Required | Type     | Description             |
|--------------------|----------|----------|-------------------------|
| group [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { |                                                   |
|---|---------------------------------------------------|
| } | "group":{"lastupdate": "2012-01-01 00:01:01.001"} |

#### **Note**: See information about listings.

#### Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "group"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

## <span id="page-77-1"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 78/214 Arguments: **Argument Required Type Description**

![](_page_78_Picture_0.jpeg)

| group | YES | json Array | An Array of JSON Object            |
|-------|-----|------------|------------------------------------|
|       |     |            | of type <model entity="">.</model> |

#### Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-78-0"></span>*Interface::***Happyhours**

Interface responsible for processing all Requests concerning instances of: *happyhour*.

## Model Entities: *Happyhour*

## <span id="page-78-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

### Arguments:

| Argument  | Required | Type  | Description                                                   |
|-----------|----------|-------|---------------------------------------------------------------|
| happyhour | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

### Each instance inside the Array must obey the following structure:

| happyhour [codigo] | YES | integer | Happyhour ID. |
|--------------------|-----|---------|---------------|
|                    |     |         |               |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 79/214

![](_page_78_Picture_20.jpeg)

![](_page_78_Picture_21.jpeg)

![](_page_79_Picture_0.jpeg)

{ "happyhour":[ {"codigo":1}, {"codigo":2} ] }

#### Responses:

| Response Code                                   | Description                                                                                                                                                                                                                        |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "happyhour"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                 |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-79-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument           | Required | Type    | Description   |
|--------------------|----------|---------|---------------|
| happyhour [codigo] | YES      | integer | Happyhour ID. |

### Example request using JSON:

| {             |
|---------------|
| "happyhour":{ |
| "codigo":2    |
| }             |
| }             |

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 80/214

![](_page_79_Picture_18.jpeg)

![](_page_80_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                             |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "happyhour"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                   |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |  |

#### <span id="page-80-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "happyhour" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"happyhour":[ |                                                                                                 |
|---------------------|-------------------------------------------------------------------------------------------------|
|                     | {"codigo":1,"descricao":"Oferta 2º","dom":0,},<br>{"codigo":2,"descricao":"Oferta 3º","dom":1,} |
| ]<br>()             |                                                                                                 |

**Note**: See information about listings.

## <span id="page-80-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 81/214

![](_page_81_Picture_0.jpeg)

## Arguments:

| Argument               | Required | Type     | Description             |
|------------------------|----------|----------|-------------------------|
| happyhour [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

{ "happyhour":{"lastupdate": "2012-01-01 00:01:01.001"} }

## Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "happyhour" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

## <span id="page-81-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument               | Required | Type     | Description             |
|------------------------|----------|----------|-------------------------|
| happyhour [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

| {<br>} | "happyhour":{"lastupdate": "2012-01-01 00:01:01.001"} |
|--------|-------------------------------------------------------|
|        |                                                       |

## **Note**: See information about listings.

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 82/214

![](_page_81_Picture_20.jpeg)

![](_page_81_Picture_21.jpeg)

![](_page_82_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "happyhour" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### <span id="page-82-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

#### Arguments:

| Argument  | Required | Type       | Description                                                   |
|-----------|----------|------------|---------------------------------------------------------------|
| happyhour | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-82-1"></span>*Interface::***Invoicedocuments**

| Interface        | responsible | for | processing | all | Requests | concerning | instances | of: |
|------------------|-------------|-----|------------|-----|----------|------------|-----------|-----|
| invoicedocument. |             |     |            |     |          |            |           |     |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 83/214

![](_page_82_Picture_17.jpeg)

![](_page_83_Picture_0.jpeg)

Access to this interface requires the permission "API invoice documents" defined in developer.zonesoft.org

Model Entity: *Invoicedocument*

Related Model Entities: *Sale, Delivery*

**Note: Invoicedocument** is a specialization of the Model Entity **Document** for that reason instances of Invoicedocument may exist as instances of Document in responses from the Interface::Documents.

Use the structure of Document model entity as reference.

#### **Supported document types**: **VD**, **FT**

- FT for stores that operate inside Portugal;
- VD for stores that operate outside Portugal;

The country where the store operates is defined by a configuration inside our software applications.

#### <span id="page-83-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

#### Arguments:

| Argument                    | Required | Type       | Description                                          |
|-----------------------------|----------|------------|------------------------------------------------------|
| invoicedocument [doc]       | YES      | string(2)  | The document type ID.                                |
| invoicedocument [serie]     | YES      | string(20) | The ID of the document<br>series.                    |
| invoicedocument<br>[numero] | YES      | integer    | The document number in<br>for given document series. |

#### Example request using JSON:

```
{
"invoicedocument":{
        "numero":"1","doc":"FT","serie":"1L111025"
        }
}
```
## Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 84/214

![](_page_84_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                                   |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "invoicedocument"<br>of type <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                            |

#### <span id="page-84-0"></span>**Action::***getInstances*

Returns a list (Array) of complete instances (with their dependent entities) of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                                      |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "invoicedocument"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                               |

### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

(...) "invoicedocument":[ {"numero":"1","doc":"FT","serie":"1L111025"}, {"numero":"122","doc":"FT","serie":"1L111025"} ] (...)

**Note**: See information about listings.

### <span id="page-84-1"></span>**Action::***saveInstance*

Allows to save an instance of the Model Entity, and sign it with a valid certification key.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 85/214

![](_page_85_Picture_0.jpeg)

If a **Delivery** instance is set on the *invoicedocument.delivery* property, that information will be used by our software for delivery management.

Updates are not supported - attempts to save an existing invoice document will cause a new invoice document to be created and returned in the response.

The client at which the document is created for must already exist. If the client does not exist, the document will issued to the client with id 0 (zero).

### **Note:**

Clients with ids 0 and 1 (zero and one) are reserved by our software applications and will have predefined workflows and behaviours when processing the document - explanation about those behaviours fall outside the scope of this document and API's support channel. Support requests about those behaviours sent to the API's support channel will not be processed.

| Argument                            | Required  | Type      | Description                                                     |  |
|-------------------------------------|-----------|-----------|-----------------------------------------------------------------|--|
| invoicedocument [doc]               | YES       | string(2) | The document type ID.<br>(VD,FT)                                |  |
| invoicedocument [cliente]           | YES       | integer   | The client ID.                                                  |  |
| invoicedocument<br>[ivaincluido]    | YES       | integer   | This field should always be<br>1.                               |  |
| Invoicedocument<br>[fornecedor]     | YES       | Integer   | Supplier ID                                                     |  |
| invoicedocument[delivery]           | NO   null | object    | A JSON Object<br>of type<br><delivery> model entity.</delivery> |  |
| invoicedocument[emp]                | NO   0    | integer   | Operator ID.                                                    |  |
| invoicedocument [vendas]            | YES       | array     | Sales lines                                                     |  |
| invoicedocument<br>[vendas][codigo] | YES       | integer   | Product ID.                                                     |  |

Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 86/214

![](_page_85_Picture_13.jpeg)

![](_page_85_Picture_14.jpeg)

![](_page_86_Picture_0.jpeg)

| invoicedocument<br>[vendas][qtd]      | YES | float  | Product quantity          |
|---------------------------------------|-----|--------|---------------------------|
| invoicedocument<br>[vendas][punit]    | YES | float  | Price for Unit of product |
| invoicedocument<br>[vendas][desconto] | YES | float  | Discount in value         |
| invoicedocument<br>[vendas][obs]      | NO  | string | Remarks/observations      |

| invoicedocument   | NO   1 | integer | Wharehouse ID. |
|-------------------|--------|---------|----------------|
| [vendas][armazem] |        |         |                |

#### Example request using JSON:

| { |    |                                       |
|---|----|---------------------------------------|
|   |    | "invoicedocument": [{                 |
|   |    | "loja": 1,                            |
|   |    | "doc": "FT",                          |
|   |    | "cliente": 0,                         |
|   |    | "pagamento": 1,                       |
|   |    | "ivaincluido": 1,                     |
|   |    | "fornecedor": 1,                      |
|   |    | "vendas": [{                          |
|   |    | "codigo": 21,                         |
|   |    | "qtd": 1,                             |
|   |    | "punit": 1,                           |
|   |    | "desconto": 0,                        |
|   |    | "obs": ""<br>},                       |
|   |    | {                                     |
|   |    | "codigo": 10,                         |
|   |    | "qtd": 1,                             |
|   |    | "punit": 2,                           |
|   |    | "desconto": 0.50,                     |
|   |    | "obs": ""                             |
|   |    | }],                                   |
|   |    | "delivery":{                          |
|   |    | "morada": "delivery address",         |
|   |    | "dataentrega": "2018-11-01 04:30:01", |
|   |    | "obs": "some extra info",             |
|   |    | "contacto": "960960960"               |
|   | }] |                                       |
| } |    |                                       |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 87/214

![](_page_87_Picture_0.jpeg)

#### Responses:

| Response Code                                   | Description                                                                            |
|-------------------------------------------------|----------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | Document has been saved                                                                |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while saving the Document.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                     |

#### **Note:**

Upon a successful save the invoice document is returned in the response and it will have a new property "pdf" that will contain the url for the invoice pdf file. The url will be available for 30 days.

#### <span id="page-87-0"></span>**Action::***setInstanceAsNulled*

Allows you to nullify an instance of the Model Entity that has been has been saved by the previous method. To use this method, the client\_id used must have this active property, this same activation is not automatic and can only be done by Zone Soft, this entity only accepts documents of type (VD, FT).

#### Arguments:

| Argument                         | Required | Type      | Description                                          |
|----------------------------------|----------|-----------|------------------------------------------------------|
| invoicedocument [doc]            | YES      | string(2) | The document type ID.<br>(VD,FT)                     |
| invoicedocument [serie]          | YES      | string    | The ID of the document<br>series.                    |
| invoicedocument [numero]         | YES      | integer   | The document number in<br>for given document series. |
| invoicedocument<br>[descanulado] | YES      | string    | Reason<br>why<br>document<br>was nullified.          |

## Example request using JSON:

{ "invoicedocument": { "loja": 1, "doc": "FT",

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 88/214

![](_page_88_Picture_0.jpeg)

}

}

 "serie": "AP2017L1", "numero": 67, "descanulado": "MOTIVO DA ANULAÇÂO"

## Responses:

| Response Code                                   | Description                                                                                   |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | Invoice Document was nullified                                                                |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error nullifying the Invoice Document.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                            |

## <span id="page-88-0"></span>*Interface::***Movements**

Interface responsible for processing all Requests concerning instances of: *movements*.

#### Model Entity: *Movements*

#### <span id="page-88-1"></span> **Action::***getInstance*

Returns the requested Model Entity instance.

| Arguments:          |          |          |                                   |
|---------------------|----------|----------|-----------------------------------|
| Argument            | Required | Type     | Description                       |
| movements[cartao]   | YES      | Integer  | The movements type ID.            |
| movements[codigo]   | YES      | Integer  | The ID of the movement<br>codigo. |
| movements[pos]      | YES      | integer  | The ID of the movement<br>pos.    |
| movements[datahora] | YES      | datetime | Verification Timestamp.           |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 89/214

![](_page_88_Picture_16.jpeg)

![](_page_88_Picture_17.jpeg)

![](_page_89_Picture_0.jpeg)

{

}

 "movement": { "cartao":2, "codigo": 16, "pos": 1, "datahora": "2012-04-11 12:30:23" }

## <span id="page-89-0"></span>**Action::***getInstances*

Returns a list (Array) of complete instances (with their dependent entities) of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "movement" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_89_Picture_8.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 90/214

![](_page_90_Picture_0.jpeg)

```
 "nome": "Tecnico",
 "pos": 2,
 "processado": 1,
 "qtd": 1,
 "serie": 0,
 "sync": 1,
 "valor": 1,
 "_errors": [] 
 }
 ]
(...)
```
**Note**: See information about listings.

## <span id="page-90-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| movements[lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

```
{
       "movement":{
             "lastupdate": "2017-05-08 00:01:00"
       }
}
```
## Responses:

| Response Code                       | Description                                                                                                                               |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "movement" of type Array - see document for<br>the model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                        |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 91/214

![](_page_90_Picture_16.jpeg)

![](_page_90_Picture_17.jpeg)

![](_page_91_Picture_0.jpeg)

**Note**: See information about listings.

## <span id="page-91-0"></span>*Interface::***Numdocseries**

Interface responsible for processing all Requests relative to instances of document's series numbering: *numdocseries*.

## Model Entity: *Numdocserie*

## <span id="page-91-1"></span>**Action::***getInstances*

Returns a list (Array) of complete instances (with their dependent entities) of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "numdocserie"<br>of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_91_Figure_11.jpeg)

**Note**: See information about listings.

<span id="page-91-2"></span>**Action::***saveInstances*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 92/214

![](_page_92_Picture_0.jpeg)

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument    | Required | Type        | Description                                            |
|-------------|----------|-------------|--------------------------------------------------------|
| numdocserie | YES      | JSON object | A JSON Object<br>of type<br><model entity="">.</model> |

#### Example de pedido em *JSON*:

| ()              |                                              |
|-----------------|----------------------------------------------|
| "numdocserie":[ |                                              |
|                 | {"numero":1,"doc":"RC","serie":"1L111025"},  |
|                 | {"numero":122,"doc":"FA","serie":"1L111022"} |
| ]               |                                              |
| ()              |                                              |

#### Responses:

| Response Code                                   | Description                                                                                    |
|-------------------------------------------------|------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | The instance was successfully processed.                                                       |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while trying to save the instance.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                             |

**Note**: The instance to be processed must conform to the complete structure of the Model Entity.

## <span id="page-92-0"></span>*Interface::***Operators**

Interface responsible for processing all Requests concerning instances of *operadores (employees)* - *operator*.

Model Entities: *Operator* 

## <span id="page-92-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 93/214

![](_page_92_Picture_19.jpeg)

![](_page_92_Picture_20.jpeg)

![](_page_93_Picture_0.jpeg)

## Arguments: **Argument Required Type Description operator** YES Array An Array of JSON Object of type *<Model Entity>*.

## Each instance inside the Array must obey the following structure:

## Example request using JSON:

| { | "operator":[ | {"codigo":11},<br>{"codigo":12} |
|---|--------------|---------------------------------|
| } | ]            |                                 |

## Responses:

| Response Code                                   | Description                                                                                                                                                                                                                       |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "operator"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

## <span id="page-93-0"></span>**Action::***getActiveInstances*

Returns a list (*Array*) containing all instances of the Model Entity that are marked as 'active'.

## Arguments: Optional to use the arguments for the listings.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 94/214

![](_page_93_Picture_17.jpeg)

![](_page_93_Picture_18.jpeg)

![](_page_94_Picture_0.jpeg)

Responses:

| Response Code                       | Description                                                                                                                                                             |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "operator"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_94_Figure_4.jpeg)

**Note**: See information about listings.

#### <span id="page-94-0"></span>**Action::***getInactiveInstances*

Returns a list (*Array*) containing all instances of the Model Entity that are marked as 'inactive'.

Arguments: Optional to use the arguments for the listings.

Responses:

| Response Code                       | Description                                                                                                                                                             |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "operator"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | Não foram encontradas instâncias desta Model Entity.                                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

(...)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 95/214

![](_page_94_Picture_18.jpeg)

![](_page_94_Picture_19.jpeg)

![](_page_95_Picture_0.jpeg)

```
"operator":[
         {"codigo":25,"foto":"","bloqueado":1,(...)},
         {"codigo":18,"foto":"","bloqueado":1,(...)}
         ]
(...)
```
<span id="page-95-0"></span>**Note**: See information about listings.

### **Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument          | Required | Type    | Description  |
|-------------------|----------|---------|--------------|
| operator [codigo] | YES      | integer | Operator ID. |

#### Example request using JSON:

```
{
 "operator":{"codigo":2}
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"operator"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## <span id="page-95-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 96/214

![](_page_95_Picture_18.jpeg)

![](_page_95_Picture_19.jpeg)

![](_page_96_Picture_0.jpeg)

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                             |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "operator"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"operator":[
         {"codigo":11,"foto":"","bloqueado":0,(...)},
         {"codigo":12,"foto":"","bloqueado":1,(...)}
         ]
(...)
```
**Note**: See information about listings.

## <span id="page-96-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

|  | Arguments: |
|--|------------|
|  |            |

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| operator [lastupdate] | YES      | datetime | Verification Timestamp. |

### Example request using JSON:

```
{
        "operator":{"lastupdate": "2012-01-01 00:01:01.001"}
}
```
Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 97/214

![](_page_97_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                               |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "operator" of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                        |

<span id="page-97-0"></span>**Note**: See information about listings.

#### **Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| operator | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-97-1"></span>**Action::***setFullSync*

Mark all Model Entities to be synchronized.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 98/214

![](_page_97_Picture_17.jpeg)

![](_page_97_Picture_18.jpeg)

![](_page_98_Picture_0.jpeg)

#### Responses:

| Response Code                        | Description                                                                                             |
|--------------------------------------|---------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In Response, an (empty) instance of type <model entity=""><br/>inside the attribute "operator".</model> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.         |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                      |

## <span id="page-98-0"></span>*Interface::***Options**

Interface responsible for processing all Requests concerning instances of group's options: *options*.

#### Model Entities: *Option*

#### <span id="page-98-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| option   | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| option [codigo]<br>YES<br>integer<br>Option ID. |  |
|-------------------------------------------------|--|
|-------------------------------------------------|--|

## Example request using JSON:

| {             |
|---------------|
| "option":[    |
| {"codigo":1}, |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 99/214

![](_page_99_Picture_0.jpeg)

}

| {"codigo":2}<br>] |  |  |
|-------------------|--|--|
|                   |  |  |

#### Responses:

| Response Code                                   | Description                                                                                                                                                                                                                |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "option" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                         |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-99-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument        | Required | Type    | Description |
|-----------------|----------|---------|-------------|
| option [codigo] | YES      | integer | Option ID.  |

#### Example request using JSON:

| {          |  |
|------------|--|
| "option":{ |  |
| "codigo":2 |  |
| }          |  |
| }          |  |
|            |  |

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 100/214

![](_page_99_Picture_18.jpeg)

![](_page_99_Picture_19.jpeg)

![](_page_100_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"option"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |

#### <span id="page-100-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

### Responses:

| Response Code                       | Description                                                                                                                                                           |  |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "option"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                         |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"option":[ |                                                                                                 |
|------------------|-------------------------------------------------------------------------------------------------|
|                  | {"codigo":1,"descricao":"Opção 1","grupo":1,},<br>{"codigo":2,"descricao":"Opção 2","grupo":1,} |
| ]<br>()          |                                                                                                 |

**Note**: See information about listings.

## <span id="page-100-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 101/214

![](_page_100_Picture_18.jpeg)

![](_page_101_Picture_0.jpeg)

{

}

## Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| option [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"option:{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                                                        |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "option" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                 |

## <span id="page-101-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

## Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| option [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

| { |                                                    |
|---|----------------------------------------------------|
|   | "option":{"lastupdate": "2012-01-01 00:01:01.001"} |
| } |                                                    |

## **Note**: See information about listings.

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 102/214

![](_page_101_Picture_20.jpeg)

![](_page_101_Picture_21.jpeg)

![](_page_102_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "option"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### <span id="page-102-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

#### Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| option   | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-102-1"></span>*Interface::***Paymentoptions**

Interface responsible for processing all Requests concerning instances of the types of payments options available: *paymentoptions*.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 103/214

![](_page_102_Picture_17.jpeg)

![](_page_103_Picture_0.jpeg)

## Model Entities: *PaymentOption*

## <span id="page-103-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

## Arguments:

| Argument           | Required | Type    | Description       |
|--------------------|----------|---------|-------------------|
| paymentoption [id] | YES      | integer | PaymentOption ID. |

## Example request using JSON:

{ "paymentoption":{ "id":2 } }

## Responses:

| Response Code                       | Description                                                                                                                                                              |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "paymentOption" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |

## <span id="page-103-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Responses:    |             |
|---------------|-------------|
| Response Code | Description |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 104/214

![](_page_103_Picture_19.jpeg)

![](_page_103_Picture_20.jpeg)

![](_page_104_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "paymentOption" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_104_Picture_3.jpeg)

<span id="page-104-0"></span>**Note**: See information about listings.

## *Interface::***Paymenttypes**

Interface responsible for processing all Requests concerning instances of the types of payments with code > 100 available: *paymenttypes*.

Model Entities: *PaymentType*

## <span id="page-104-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument    | Required | Type       | Description                                                   |
|-------------|----------|------------|---------------------------------------------------------------|
| paymenttype | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 105/214

![](_page_104_Picture_18.jpeg)

![](_page_104_Picture_19.jpeg)

![](_page_105_Picture_0.jpeg)

| paymenttype [codigo]                                              | YES | integer | PaymentType ID. |
|-------------------------------------------------------------------|-----|---------|-----------------|
| Example request using JSON:                                       |     |         |                 |
| {<br>"paymenttype":[<br>{"codigo":11},<br>{"codigo":12}<br>]<br>} |     |         |                 |

### Responses:

| Response Code                                   | Description                                                                                                                                                                                                                              |  |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"paymentType"<br>of type<br>Array <model entity=""> - see document for the model entity<br/>structure.</model> |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                                   |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                       |  |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-105-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

#### Arguments:

| Argument             | Required | Type    | Description     |
|----------------------|----------|---------|-----------------|
| paymenttype [codigo] | YES      | integer | PaymentType ID. |

#### Example request using JSON:

| {<br>"paymenttype":{<br>"codigo":2 |
|------------------------------------|
|                                    |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 106/214

![](_page_106_Picture_0.jpeg)

|   | } |  |  |  |
|---|---|--|--|--|
| } |   |  |  |  |

### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "paymenttype"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## <span id="page-106-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Response Code                       | Description                                                                                                                                                               |  |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "paymentType"<br>of type Array <model entity="">-<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                             |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |  |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_106_Figure_9.jpeg)

## **Note**: See information about listings.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 107/214

![](_page_106_Picture_16.jpeg)

![](_page_106_Picture_17.jpeg)

Responses:

![](_page_107_Picture_0.jpeg)

{

}

## <span id="page-107-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument                    | Required | Type     | Description             |
|-----------------------------|----------|----------|-------------------------|
| paymenttype<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"paymenttype":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response<br>inside the<br>attribute "paymentType" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

### <span id="page-107-1"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument                    | Required | Type     | Description             |
|-----------------------------|----------|----------|-------------------------|
| paymenttype<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 108/214

![](_page_107_Picture_19.jpeg)

![](_page_107_Picture_20.jpeg)

![](_page_108_Picture_0.jpeg)

{

}

"paymenttype":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                                             |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "paymentType" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                         |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |  |

<span id="page-108-0"></span>**Note**: See information about listings.

## **Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument    | Required | Type       | Description                                                   |
|-------------|----------|------------|---------------------------------------------------------------|
| paymenttype | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 109/214

![](_page_108_Picture_16.jpeg)

![](_page_108_Picture_17.jpeg)

![](_page_109_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-109-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

Responses:

| Response Code                        | Description                                                                                                    |  |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "paymentType".</model<br> |  |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                             |  |

# <span id="page-109-1"></span>*Interface::***Productioncentres**

Interface responsible for processing all Requests concerning instances of: *productioncentre*.

## Model Entities: *Productioncentre*

## <span id="page-109-2"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

## Arguments:

| Argument         | Required | Type  | Description                                                   |
|------------------|----------|-------|---------------------------------------------------------------|
| productioncentre | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Each instance inside the Array must obey the following structure:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 110/214

![](_page_109_Picture_21.jpeg)

![](_page_109_Picture_22.jpeg)

![](_page_110_Picture_0.jpeg)

| productioncentre<br>[codigo] | YES | integer | Productioncentre ID |
|------------------------------|-----|---------|---------------------|
|                              |     |         |                     |

#### Example request using JSON:

```
{
"productioncentre":[
         {"codigo":1},
         {"codigo":2}
         ]
}
```
### Responses:

| Response Code                                   | Description                                                                                                                                                                                                                                   |  |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"productioncentre"<br>of type<br>Array <model entity=""> - see document for the model entity<br/>structure.</model> |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                                        |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                            |  |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-110-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

#### Arguments:

| Argument                     | Required | Type    | Description          |
|------------------------------|----------|---------|----------------------|
| productioncentre<br>[codigo] | YES      | integer | Productioncentre ID. |

### Example request using JSON:

{

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 111/214

![](_page_110_Picture_17.jpeg)

![](_page_110_Picture_18.jpeg)

![](_page_111_Picture_0.jpeg)

"productioncentre":{ "codigo":2 } }

#### Responses:

| Response Code                       | Description                                                                                                                                                                    |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "productioncentre"<br>of type <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                             |

#### <span id="page-111-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                                       |  |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "productioncentre"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                                     |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                                |  |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                                    |  |
|---------------------------------------|--|
| "productioncentre":[                  |  |
| {"codigo":1,"descricao":"Bar ",},     |  |
| {"codigo":2,"descricao":"Balcao 22",} |  |
| ]                                     |  |
| ()                                    |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 112/214

![](_page_112_Picture_0.jpeg)

{

}

**Note**: See information about listings.

## <span id="page-112-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument                         | Required | Type     | Description             |
|----------------------------------|----------|----------|-------------------------|
| productioncentre<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"productioncentre":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                                                                          |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute<br>"productioncentre"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                                      |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                                   |  |

## <span id="page-112-1"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

## Arguments:

| Argument                         | Required | Type     | Description             |
|----------------------------------|----------|----------|-------------------------|
| productioncentre<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 113/214

![](_page_112_Picture_20.jpeg)

![](_page_112_Picture_21.jpeg)

![](_page_113_Picture_0.jpeg)

{

}

"productioncentre":{"lastupdate": "2012-01-01 00:01:01.001"}

### **Note**: See information about listings.

## Responses:

| Response Code                       | Description                                                                                                                                                                       |  |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "productioncentre"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                                   |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                                |  |

## <span id="page-113-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

#### Arguments:

| Argument         | Required | Type       | Description                                                   |
|------------------|----------|------------|---------------------------------------------------------------|
| productioncentre | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 114/214

![](_page_113_Picture_17.jpeg)

![](_page_113_Picture_18.jpeg)

![](_page_114_Picture_0.jpeg)

# <span id="page-114-0"></span>*Interface::***Products**

Interface responsible for processing all Requests concerning instances of: products.

## Model Entity: *Produtos*

Related Entities: *Unit, Family, SubFamily, Store, ExemptionReason*

## <span id="page-114-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| product  | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| product [codigo] | YES | integer | Product ID. |
|------------------|-----|---------|-------------|
|------------------|-----|---------|-------------|

## Example request using JSON:

```
{
"product":[
         {"codigo":11},
         {"codigo":12}
         ]
}
```
Responses:

| Response Code              | Description                                                                                                                                                                                                                         |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"product"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 115/214

![](_page_114_Picture_20.jpeg)

![](_page_114_Picture_21.jpeg)

![](_page_115_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message. |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                     |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-115-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

#### Arguments:

| Argument         | Required | Type    | Description |
|------------------|----------|---------|-------------|
| product [codigo] | YES      | integer | Product ID. |

#### Example request using JSON:

```
{
"product":{
          "codigo":2
          }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                              |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"product"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |

## <span id="page-115-1"></span>**Action::***getInstances*

Returns a list (Array) of instances da Model Entity.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 116/214

![](_page_115_Picture_18.jpeg)

![](_page_115_Picture_19.jpeg)

![](_page_116_Picture_0.jpeg)

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                            |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "product"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"product":[
         {"codigo":1,"descricao":"Manteiga",(...)},
         {"codigo":2,"descricao":"Porta da Ravel",(...)}
         ]
(...)
```
**Note**: See information about listings.

## <span id="page-116-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument             | Required | Type     | Description             |
|----------------------|----------|----------|-------------------------|
| product [lastupdate] | YES      | datetime | Verification Timestamp. |

### Example request using JSON:

```
{
        "product":{"lastupdate": "2012-01-01 00:01:01.001"}
}
```
**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 117/214

![](_page_117_Picture_0.jpeg)

### Responses:

| Response Code                       | Description                                                                                                                                                            |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response<br>inside the<br>attribute "product" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |

## <span id="page-117-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument             | Required | Type     | Description             |
|----------------------|----------|----------|-------------------------|
| product [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

| "product":{"lastupdate": "2012-01-01 00:01:01.001"} |  |
|-----------------------------------------------------|--|
|                                                     |  |

## Responses:

| Response Code                       | Description                                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "product" of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                       |

### **Note**: See information about listings.

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 118/214

![](_page_117_Picture_17.jpeg)

![](_page_117_Picture_18.jpeg)

![](_page_118_Picture_0.jpeg)

{

}

## <span id="page-118-0"></span>**Action::***getNextCodigo*

Returns the next available produtc id.

## Example request using JSON:

"product":{}

## Responses:

| Response Code                       | Description                                                                                                                             |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Returns an instance of <model entity=""> which porperty<br/>'codigo' will contain the next available Product ID to be<br/>used.</model> |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                      |

## <span id="page-118-1"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| product  | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |  |  |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |  |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |  |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |  |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 119/214

![](_page_118_Picture_18.jpeg)

![](_page_118_Picture_19.jpeg)

![](_page_119_Picture_0.jpeg)

**Note:** In situations of updating products with associated sales only the modifications allowed by law will be persisted.

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

#### <span id="page-119-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

Responses:

| Response Code                        | Description                                                                                                |
|--------------------------------------|------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "product".</model<br> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.            |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                         |

## <span id="page-119-1"></span>*Interface::***Productstocks**

Interface responsible for processing all Requests concerning instances of products stocks: *productstock*.

Model Entities: *ProductStock*

#### <span id="page-119-2"></span>**Action::***getCurrentStockInstances*

Returns a list (*Array*) containing the instances of the Model Entity requested in the request - the returned values refer to the date the request is made.

#### Arguments:

| Argument     | Required | Type  | Description                                                   |
|--------------|----------|-------|---------------------------------------------------------------|
| productstock | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 120/214

![](_page_119_Picture_19.jpeg)

![](_page_119_Picture_20.jpeg)

![](_page_120_Picture_0.jpeg)

## Each instance within the Request Array must obey the following structure:

| Argument                             | Required | Type    | Description              |
|--------------------------------------|----------|---------|--------------------------|
| productstock [loja]                  | YES      | integer | Store ID.                |
| productstock [produto]               | YES      | integer | Product ID.              |
| productstock [armazem]               | NO       | integer | Wharehouse ID.           |
| productstock<br>[uid_caracteristica] | NO       | integer | Characteristic combo ID. |

#### Example request using JSON:

| "productstock":[                                           |  |
|------------------------------------------------------------|--|
| {"produto":11,"loja":1},                                   |  |
| {"produto":12,"loja":1,"armazem":1},                       |  |
| {"produto":12,"loja":1,"armazem":1,"uid_caracteristica":1} |  |
| ]                                                          |  |
| }                                                          |  |

#### Responses:

| Response Code                       | Description                                                                                                                                                              |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "productstock" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                                                                                            |
|-----------------------------------------------------------------------------------------------|
| "productstock":[                                                                              |
| {"produto":11,"loja":1,"stock":232.22,"stkmin":0,"stkmax":1000.45,"data":"2013-01-01"},       |
| {"produto":12,"loja":1,"armazem":1,"stock":212.22,"stkmin":0,"stkmax":0,"data":"2013-01-01"}, |
| ]                                                                                             |
| ()                                                                                            |

### **Note**: The options in the listings do not apply.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 121/214

![](_page_121_Picture_0.jpeg)

## <span id="page-121-0"></span>**Action::***getCurrentStockInstancesByBarcode*

Returns a list (*Array*) containing the instances of the Model Entity requested in the request - the returned values refer to the date the request is made.

Arguments:

| Argument     | Required | Type  | Description                                                   |
|--------------|----------|-------|---------------------------------------------------------------|
| productstock | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance within the Request Array must obey the following structure:

| Argument                             | Required | Type    | Description              |
|--------------------------------------|----------|---------|--------------------------|
| productstock [loja]                  | YES      | integer | Store ID.                |
| productstock<br>[codbarras]          | YES      | string  | Product Bar code.        |
| productstock [armazem]               | NO       | integer | Wharehouse ID.           |
| productstock<br>[uid_caracteristica] | NO       | integer | Characteristic combo ID. |

#### Example request using JSON:

| {                                                                               |
|---------------------------------------------------------------------------------|
| "productstock":[                                                                |
| {"codbarras":"1247328497483278238","loja":1},                                   |
| {"codbarras":"1247328497483278232","loja":1,"armazem":1},                       |
| {"codbarras":"1247328497483278333","loja":1,"armazem":1,"uid_caracteristica":1} |
| ]                                                                               |
| }                                                                               |
|                                                                                 |

#### Responses:

| Response Code                       | Description                                                                                                                                                              |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "productstock" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 122/214

![](_page_121_Picture_16.jpeg)

![](_page_121_Picture_17.jpeg)

![](_page_122_Picture_0.jpeg)

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"productstock":[
        {"produto":11,"loja":1,"stock":232.22,"stkmin":0,"stkmax":1000.45,"data":"2013-01-01"},
        {"produto":12,"loja":1,"armazem":1,"stock":212.22,"stkmin":0,"stkmax":0,"data":"2013-01-01"},
        ]
(...)
```
**Note**: The options in the listings do not apply.

## <span id="page-122-0"></span>**Action::***getCurrentStockInStores*

Returns an Array of instances of the Model Entity - one instance per store - the returned stock value refers to the date the order is placed.

If the *caracteristica\_id* is supplied in the request, the value of the property *stock* in each instance of the response refers to the quantity in each store of the combination produto + combinations of characteristics in which *id\_id* is present. If the\_id\_id is not supplied, the value of the property *stock* in each instance of the response returns the existing quantity of the produto in each store - one instance per produto + combination is returned.

The response only includes instances whose value of the property *'stock'* is greater than 0.

In the Response a new property is returned *Store* representing an instance of the Model Entity *Store* containing store contact information - see Example Response. In Response is returned a new property *descricao* of type string representing the name of the combination of characteristics associated with the produto - see example of Response.

### Arguments:

| Argument     | Required | Type  | Description                                                   |
|--------------|----------|-------|---------------------------------------------------------------|
| productstock | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance within the Request Array must obey the following structure:

| Argument               | Required | Type    | Description |
|------------------------|----------|---------|-------------|
| productstock [produto] | YES      | integer | Product ID. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 123/214

![](_page_122_Picture_18.jpeg)

![](_page_122_Picture_19.jpeg)

![](_page_123_Picture_0.jpeg)

| productstock<br>[caracteristica_id] | NO | integer | Characteristic combo ID. |
|-------------------------------------|----|---------|--------------------------|
|-------------------------------------|----|---------|--------------------------|

#### Example request using JSON:

{ "productstock": {"produto":6,"caracteristica\_id":9} }

Responses:

| Response Code                       | Description                                                                                                                                                              |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "productstock" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                                                                                              |
|-------------------------------------------------------------------------------------------------|
| "productstock":[                                                                                |
| {"loja":6,"produto":6,"uid_caracteristica":229,"stock":20,"data":"2014-03-27","descricao":"T    |
| SHIRT - Cor: Laranja, Tamanho: L","caracteristica_id":9,"Store":{"codigo":6,"descricao":"Teste  |
| Sonia","designacao":"Loja<br>Teste<br>Entroncamento","morada":"Rua<br>ao<br>pé<br>da<br>rotunda |
| 23","numero_porta":"111","cod_postal":"1000-100","localidade":"Entroncamento"}},                |
| {"loja":6,"produto":6,"uid_caracteristica":230,"stock":27,"data":"2014-03-27","descricao":"T    |
| SHIRT - Tamanho: XS, Cor: Azul","caracteristica_id":9,"Store":{"codigo":6,"descricao":"Teste    |
| Sonia","designacao":"Loja<br>Teste<br>Entroncamento","morada":"Rua<br>ao<br>pé<br>da<br>rotunda |
| 23","numero_porta":"111","cod_postal":"1000-100","localidade":"Entroncamento"}}                 |
| ]                                                                                               |
| ()                                                                                              |
|                                                                                                 |

**Note**: The options in the listings do not apply.

## <span id="page-123-0"></span>**Action::***getStockInstanceByDate*

Returns an instance of the Model Entity on the requested date.

Arguments: **Argument Required Type Description**

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 124/214

![](_page_124_Picture_0.jpeg)

}

{

}

| productstock [loja]                  | YES | integer | Store ID.                               |
|--------------------------------------|-----|---------|-----------------------------------------|
| productstock [produto]               | YES | integer | Product ID.                             |
| productstock [data]                  | YES | date    | Date in which to obtain the<br>instance |
| productstock [armazem]               | NO  | integer | Wharehouse ID.                          |
| productstock<br>[uid_caracteristica] | NO  | integer | Characteristic combo ID.                |

#### Example request using JSON:

{ "productstock":{"produto":11,"loja":1,"data":"2013-01-01"} }

#### Example de um *Request JSON para um armazém*:

{ "productstock":{"produto":12,"loja":1,"armazem":1,"data":"2013-01-01"}

## Example de um *Request JSON para um armazém e combinação de caracteristicas*:

"productstock":{"produto":12,"loja":1,"armazem":1,"uid\_caracteristica":1}

## Responses:

| Response Code                       | Description                                                                                                                                                            |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "productstock" of type <model entity=""> - see<br/>document for the model entity structure</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The instance of this Model Entity was not found.                                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 125/214

![](_page_124_Picture_17.jpeg)

![](_page_125_Picture_0.jpeg)

| ()<br>"productstock":[<br>{"produto":11,"loja":1,"stock":232.22,"stkmin":0,"stkmax":1000.45,"data":"2013-01-01"},<br>{"produto":12,"loja":1,"armazem":1,"stock":212.22,"stkmin":0,"stkmax":0,"data":"2013-01-01"},<br>{"produto":12,"loja":1,"armazem":1,"stock":212.22,"stkmin":0,"stkmax":0,"data":"2013-01-01"}, |  |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| ]<br>()                                                                                                                                                                                                                                                                                                             |  |

**Note**: The options in the listings do not apply.

## <span id="page-125-0"></span>*Interface::***Productstocksmovements**

Interface responsible for processing all Requests concerning instances of movements of product's stocks: *productstockmovement* .

#### Model Entities: *Productstockmovement*

#### <span id="page-125-1"></span>**Action::***getInstances*

Returns a list (*Array*) containing the instances of the Model Entity requested in the request - the returned values refer to the logged in store.

## Arguments:

| Argument             | Required | Type   | Description                                             |
|----------------------|----------|--------|---------------------------------------------------------|
| productstockmovement | YES      | Object | An JSON Object<br>of type<br><model entity="">.</model> |

## Each instance within the Request Array must obey the following structure:

| Argument                                     | Required | Type    | Description              |
|----------------------------------------------|----------|---------|--------------------------|
| productstockmovement<br>[produto]            | YES      | integer | Product ID.              |
| productstockmovement<br>[armazem]            | NO       | integer | Wharehouse ID            |
| productstockmovement<br>[uid_caracteristica] | NO       | integer | Characteristic combo ID. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 126/214

![](_page_125_Picture_17.jpeg)

![](_page_125_Picture_18.jpeg)

![](_page_126_Picture_0.jpeg)

### Example request using JSON:

| { |                                                   |
|---|---------------------------------------------------|
|   | "productstockmovement":[                          |
|   | {"produto":11},                                   |
|   | {"produto":12,"armazem":1},                       |
|   | {"produto":12,"armazem":1,"uid_caracteristica":1} |
| ] |                                                   |
| } |                                                   |

#### Responses:

| Response Code                       | Description                                                                                                                                                                                  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute<br>"productstockmovement"<br>of<br>type<br>Array <model entity=""> - see document for the model entity<br/>structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                                                |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                                           |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"productstockmovement":[
        {"produto":11,"loja":1,"qtd":-232.22,"doc":"FA","numero":145,"datahora":"2013-01-01 
        08:30:12",...},
        {"produto":11,"loja":1,"qtd":-1,"doc": "FA","numero":144,"datahora":"2013-01-01 09:30:12",...},
        ]
(...)
```
**Note**: See information about listings.

# <span id="page-126-0"></span>*Interface::***Properties**

Interface responsible for processing all Requests concerning instances of: *property.* A property defines a type of behaviour for a value to be used by one or more products.

Model Entities: *Property*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 127/214

![](_page_127_Picture_0.jpeg)

## <span id="page-127-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument      | Required | Type    | Description  |
|---------------|----------|---------|--------------|
| property [id] | YES      | integer | Property ID. |

Example request using JSON:

{ "property":{ "id":2 } }

#### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"property"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## <span id="page-127-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Responses:                         |                                                                                                                                                                         |  |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Response Code                      | Description                                                                                                                                                             |  |
| StatusCode::ZSAPI_OK (200)         | Instances are returned in the Response inside the<br>attribute "property"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204) | No instances of this Model Entity were found.                                                                                                                           |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 128/214

![](_page_127_Picture_18.jpeg)

![](_page_127_Picture_19.jpeg)

![](_page_128_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()           |                              |
|--------------|------------------------------|
| "property":[ |                              |
|              | {"id":1,"nome":"Bar ",},     |
|              | {"id":2,"nome":"Balcao 22",} |
| ]            |                              |
| ()           |                              |

**Note**: See information about listings.

## <span id="page-128-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| property [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

```
"property":{"lastupdate": "2012-01-01 00:01:01.001"}
```
## Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "property" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

## <span id="page-128-1"></span>**Action::***getInstancesToSync*

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 129/214

![](_page_128_Picture_20.jpeg)

![](_page_128_Picture_21.jpeg)

![](_page_129_Picture_0.jpeg)

{

}

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| property [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"property":{"lastupdate": "2012-01-01 00:01:01.001"}

#### **Note**: See information about listings.

Responses:

| Response Code                       | Description                                                                                                                                                             |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "property"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                         |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |  |

#### <span id="page-129-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| property | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code | Description |
|---------------|-------------|
|---------------|-------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 130/214

![](_page_129_Picture_20.jpeg)

![](_page_130_Picture_0.jpeg)

| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note:** Each instance of the Model Entity to be processed must conform with the Model Entity structure.

#### <span id="page-130-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

| Responses: |
|------------|
|------------|

| Response Code                        | Description                                                                                                 |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "property".</model<br> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.             |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                          |

## <span id="page-130-1"></span>*Interface::***Reasonbreaks**

Interface responsible for processing all Requests concerning instances of reasons of stock breaks: *reasonbreak*.

#### Model Entity: *ReasonBreak*

### <span id="page-130-2"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 131/214

![](_page_130_Picture_19.jpeg)

![](_page_131_Picture_0.jpeg)

| Argument    | Required | Type       | Description                                                   |
|-------------|----------|------------|---------------------------------------------------------------|
| reasonbreak | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| reasonbreak [codigo] | YES | integer(11) | ReasonBreak ID. |
|----------------------|-----|-------------|-----------------|
|----------------------|-----|-------------|-----------------|

#### Example request using JSON:

```
{
"reasonbreak":[
         {"codigo":1},
         {"codigo":2}
         ]
}
```
#### Responses:

| Response Code                                   | Description                                                                                                                                                                                     |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All instances are returned in the Response inside the<br>attribute "reasonbreak"<br>of type Array - see document<br>for the model entity structure. |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                          |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                              |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-131-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

### Arguments:

| Argument             | Required | Type    | Description     |
|----------------------|----------|---------|-----------------|
| reasonbreak [codigo] | YES      | integer | ReasonBreak ID. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 132/214

![](_page_131_Picture_18.jpeg)

![](_page_131_Picture_19.jpeg)

![](_page_132_Picture_0.jpeg)

## Example request using JSON:

{ "reasonbreak":{"codigo":2} }

#### Responses:

| Response Code                       | Description                                                                                                                                                            |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "reasonbreak" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |

#### <span id="page-132-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

### Responses:

| Response Code                       | Description                                                                                                                                     |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "reasonbreak"<br>of type Array - see document<br>for the model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                              |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()              |                                                                                    |
|-----------------|------------------------------------------------------------------------------------|
| "reasonbreak":[ |                                                                                    |
| ]               | {"codigo":1,"descricao":"Lixo",()},<br>{"codigo":2,"descricao":"Fora de Prazo",()} |
| ()              |                                                                                    |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 133/214

![](_page_133_Picture_0.jpeg)

{

}

**Note**: See information about listings.

## <span id="page-133-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument                 | Required | Type     | Description             |
|--------------------------|----------|----------|-------------------------|
| reasonbreak [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"reasonbreak":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                                                                |  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response<br>inside the<br>attribute "reasonbreak" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |  |

## <span id="page-133-1"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

## Arguments:

| Argument                 | Required | Type     | Description             |
|--------------------------|----------|----------|-------------------------|
| reasonbreak [lastupdate] | YES      | datetime | Verification Timestamp. |

Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 134/214

![](_page_133_Picture_20.jpeg)

![](_page_133_Picture_21.jpeg)

![](_page_134_Picture_0.jpeg)

{

}

"reasonbreak":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                     |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "reasonbreak"<br>of type Array - see document<br>for the model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                 |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                              |

## <span id="page-134-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument    | Required | Type                                                                        | Description |
|-------------|----------|-----------------------------------------------------------------------------|-------------|
| reasonbreak | YES      | json Array<br>An Array of JSON Object<br>of type <model entity="">.</model> |             |

## Example request using JSON:

![](_page_134_Figure_9.jpeg)

## Responses:

| Response Code                   | Description                                 |
|---------------------------------|---------------------------------------------|
| StatusCode::ZSAPI_CREATED (201) | Instances have been successfully processed. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 135/214

![](_page_134_Picture_17.jpeg)

![](_page_134_Picture_18.jpeg)

![](_page_135_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

#### <span id="page-135-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

#### Responses:

| Response Code                        | Description                                                                                                    |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "reasonbreak".</model<br> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                             |

## <span id="page-135-1"></span>*Interface::***Sales**

Interface responsible for processing all Requests concerning instances of document lines: *sales*.

#### Model Entity: *Sale*

## <span id="page-135-2"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

| Arguments:                       |          |                                         |             |         |
|----------------------------------|----------|-----------------------------------------|-------------|---------|
| Argument                         | Required | Type                                    | Description |         |
| Zone Soft - 2024 www.zonesoft.pt |          | ZSAPI v3 - Integration Manual, Jan 2024 |             | 136/214 |
|                                  |          |                                         |             |         |
|                                  |          |                                         |             |         |
|                                  |          |                                         |             |         |

![](_page_136_Picture_0.jpeg)

| sale [doc]    | YES | string(3)  | The document type ID.                                |
|---------------|-----|------------|------------------------------------------------------|
| sale [serie]  | YES | string(20) | The ID of the document<br>series.                    |
| sale [numero] | YES | integer    | The document number in<br>for given document series. |
| sale [id]     | YES | integer    | Sale ID                                              |

#### Example request using JSON:

```
{
"sale":{
         "numero":1,"doc":"FA","serie":"1L111025","id":1,(...)
         }
}
```
#### Responses:

| Response Code                       | Description                                                                                                                                                  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response inside the<br>attribute "sale" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                           |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| () |                                                                      |
|----|----------------------------------------------------------------------|
|    | "sale":{"numero":1,"doc":"FA","serie":"1L111025","codigo":1,()}<br>} |
| () |                                                                      |

#### <span id="page-136-0"></span>**Action::***getInstancesFromDocument*

Returns a list (*Array*) of instances of the Model Entity relative to a specific document.

### Arguments (optionally, arguments to the listings can be used):

| Argument<br>Required<br>Type<br>Description |
|---------------------------------------------|
|---------------------------------------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 137/214

![](_page_136_Picture_17.jpeg)

![](_page_136_Picture_18.jpeg)

![](_page_137_Picture_0.jpeg)

| sale [doc]    | YES | string(3)  | The document type ID.                                |
|---------------|-----|------------|------------------------------------------------------|
| sale [serie]  | YES | string(20) | The ID of the document<br>series.                    |
| sale [numero] | YES | integer    | The document number in<br>for given document series. |

#### Example request using JSON:

![](_page_137_Figure_3.jpeg)

#### Responses:

| Response Code                       | Description                                                                                                                                                         |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "sale"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                  |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_137_Figure_7.jpeg)

# <span id="page-137-0"></span>*Interface::***Salesday**

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 138/214

![](_page_137_Picture_15.jpeg)

![](_page_138_Picture_0.jpeg)

Interface responsible for processing all Requests concerning instances of tellers' sales day: *salesday*.

Model Entity: *Salesday*

#### <span id="page-138-0"></span>**Action::***getInstance*

Get an instance of the teller last sales day instance present in the database. .

Arguments:

| Argument         | Required | Type    | Description                       |
|------------------|----------|---------|-----------------------------------|
| salesday [caixa] | YES      | integer | Teller ID.                        |
| salesday [data]  | YES      | data    | The date the record refers<br>to. |

#### Example request in *JSON:*

```
(...)
"salesday":{"caixa":1, "data":"2012-11-09"}
(...)
```
#### Responses:

| Response Code                     | Description                                                                                                                      |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)        | An instance is returned inside the attribute "salesday" of<br>type <model entity=""> - see document on entity structure.</model> |
| StatusCode::ZSAPI_NOT_FOUND (404) | No instance was found.                                                                                                           |

## <span id="page-138-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 139/214

![](_page_139_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "salesday" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"salesday":[ |                                                                             |
|--------------------|-----------------------------------------------------------------------------|
|                    | {"caixa":1, "data":"2012-11-09",()},<br>{"caixa":2, "data":"2012-11-09",()} |
| ]<br>()            |                                                                             |

**Note**: See information about listings.

#### <span id="page-139-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| salesday | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Responses:

| Response Code                                   | Description                                                                                                                                                               |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | All instances were saved successfully.                                                                                                                                    |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>A(s) instância(s) com erro não foram gravadas.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                        |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 140/214

![](_page_139_Picture_16.jpeg)

![](_page_139_Picture_17.jpeg)

![](_page_140_Picture_0.jpeg)

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-140-0"></span>**Interface::Salessessions**

Interface responsible for processing all Requests concerning instances of tellers' sales sessions*: salessession* .

#### Model Entities: *SalesSession*

#### <span id="page-140-1"></span>**Action::***closeSaleSession*

Close the sales session in use.

#### Arguments:

| Argument              | Required | Type    | Description                                                               |
|-----------------------|----------|---------|---------------------------------------------------------------------------|
| salessession [caixa]  | YES      | integer | Teller ID.                                                                |
| salessession [opencx] | YES      | string  | Operator name.                                                            |
| salessession [idcx]   | YES      | integer | Salesession ID.                                                           |
| salessession [empid]  | YES      | integer | Operator ID.                                                              |
| salessession [data]   | YES      | date    | Salesession date returned<br>in<br>action<br>response:<br>getSaleSession. |

#### Example request in *JSON:*

```
(...)
"salessession ":{"caixa":2,"opencx":"Operador 1","idcx":1,"empid":1,"data":"2013-01-01"}
(...)
```
### Responses:

| Response Code                                   | Description                                                                                                                                                                 |  |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)                      | The session was successfully closed - an instance is<br>returned inside the attribute "salessession " of type<br><model entity=""> - see entity structure document.</model> |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error closing the session. You should see<br>the returned message.                                                                                             |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 141/214

![](_page_140_Picture_18.jpeg)

![](_page_140_Picture_19.jpeg)

![](_page_141_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## <span id="page-141-0"></span>**Action::***getInstance*

Create a sales session. To open a session, a salesday must be open and active . If an open sales session already exists, that session is returned.

Arguments:

| Argument              | Required | Type    | Description    |
|-----------------------|----------|---------|----------------|
| salessession [caixa]  | YES      | integer | Teller ID.     |
| salessession [opencx] | YES      | string  | Operator name. |
| salessession [empid]  | YES      | integer | Operator ID.   |

## Example request in *JSON:*

```
(...)
"salessession ":[
                  {"caixa":1,"opencx":"Operador 1","empid":125}
         ]
(...)
```
Responses:

| Response Code                                   | Description                                                                                                                                                              |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | The instance is returned in the Response<br>inside the<br>attribute "salessession " of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An active salesday was not found.                                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                       |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"salessession ":{"idcx":12,"caixa":1,"data":"2013-01-01",(...)}
(...)
```
# <span id="page-141-1"></span>**Action::***getOpenSaleSessionInstance*

## Returns the requested Model Entity instance.

#### **Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 142/214

![](_page_141_Picture_20.jpeg)

![](_page_141_Picture_21.jpeg)

![](_page_142_Picture_0.jpeg)

## Arguments:

| Argument             | Required | Type    | Description                            |
|----------------------|----------|---------|----------------------------------------|
| salessession [caixa] | YES      | integer | Teller ID.                             |
| salessession [data]  | YES      | date    | Date of the session to be<br>searched. |

#### Example request in *JSON:*

```
(...)
"salessession ":{"caixa":2,"data":"2013-01-01"}
(...)
```
#### Responses:

| Response Code                       | Description                                                                                                                                                                 |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The session was successfully closed - an instance is<br>returned inside the attribute "salessession " of type<br><model entity=""> - see entity structure document.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | Session not found.                                                                                                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                          |

## <span id="page-142-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted into the database.

## Arguments:

| Argument     | Required | Type       | Description                                                   |
|--------------|----------|------------|---------------------------------------------------------------|
| salessession | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

### Responses:

| Response Code                   | Description                            |
|---------------------------------|----------------------------------------|
| StatusCode::ZSAPI_CREATED (201) | All instances were saved successfully. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 143/214

![](_page_142_Picture_18.jpeg)

![](_page_142_Picture_19.jpeg)

![](_page_143_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |  |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |  |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-143-0"></span>*Interface::***Salesstations**

Interface responsible for processing all Requests concerning instances of sales stations (point of sale) - *salestation*.

Model Entities: *SaleStation*

#### <span id="page-143-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument    | Required | Type  | Description                                                   |
|-------------|----------|-------|---------------------------------------------------------------|
| salestation | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| salestation [codigo] | YES | integer | SaleStation ID. |
|----------------------|-----|---------|-----------------|
|----------------------|-----|---------|-----------------|

## Example request using JSON:

| {               |                |  |  |
|-----------------|----------------|--|--|
| "salestation":[ |                |  |  |
|                 | {"codigo":11}, |  |  |
|                 | {"codigo":12}  |  |  |
| ]               |                |  |  |
| }               |                |  |  |
|                 |                |  |  |

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 144/214

![](_page_144_Picture_0.jpeg)

| Response Code                                   | Description                                                                                                                                                                                                                          |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "salestation"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                               |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                   |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-144-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument             | Required | Type    | Description     |
|----------------------|----------|---------|-----------------|
| salestation [codigo] | YES      | integer | SaleStation ID. |

#### Example request using JSON:

```
{
"salestation":{"codigo":2}
}
```
### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "salestation"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## <span id="page-144-1"></span>**Action::***getInstances*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 145/214

![](_page_144_Picture_17.jpeg)

![](_page_144_Picture_18.jpeg)

![](_page_145_Picture_0.jpeg)

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "salestation" of type Array - see document for<br>the model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                           |

Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"salestation":[
         {"codigo":11,"descricao":"Posto 11"},
         {"codigo":12,"descricao":"Posto 11"}
         ]
(...)
```
**Note**: See information about listings.

## <span id="page-145-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument                 | Required | Type     | Description             |
|--------------------------|----------|----------|-------------------------|
| salestation [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

![](_page_145_Figure_13.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 146/214

![](_page_146_Picture_0.jpeg)

## Responses:

| Response Code                       | Description                                                                                                                                                                |  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response<br>inside the<br>attribute "salestation" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |  |

#### <span id="page-146-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument                 | Required | Type     | Description             |
|--------------------------|----------|----------|-------------------------|
| salestation [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"salestation":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "salestation" of type Array - see document for<br>the model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                           |

**Note**: See information about listings.

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 147/214

![](_page_146_Picture_17.jpeg)

![](_page_146_Picture_18.jpeg)

![](_page_147_Picture_0.jpeg)

## <span id="page-147-0"></span>**Action::***getInstancesWithSettings*

Identical to **Action::***getInstances* - Returns a list (*Array*) containing all instances of the Model Entity, and each instance has the property *SaleStationSettings* populated with an *Array* of *SaleStationSetting* instances see the Model Entity Structure of **SaleStationSetting**.

## <span id="page-147-1"></span>**Action::***getInstanceWithSettings*

Identical to **Action::***getInstance* - Returns the Model Entity instance requested, with property *SaleStationSettings* populated with an *Array* of *SaleStationSetting* instances - see the Model Entity Structure of **SaleStationSetting**.

## <span id="page-147-2"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument    | Required | Type       | Description                                                   |
|-------------|----------|------------|---------------------------------------------------------------|
| salestation | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-147-3"></span>*Interface::***Saleszones**

Interface responsible for processing all Requests concerning instances of sales zones *salezone*.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 148/214

![](_page_147_Picture_20.jpeg)

![](_page_148_Picture_0.jpeg)

## Model Entities: *Salezone*

## <span id="page-148-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument          | Required | Type    | Description   |
|-------------------|----------|---------|---------------|
| salezone [codigo] | YES      | integer | Sale zone ID. |

### Example request using JSON:

| {                                        |
|------------------------------------------|
| "salezone":{                             |
| "codigo": 4,                             |
| "descricao": "Zona Interna",             |
| "lastupdate": "2018-10-24 12:42:49.477", |
| "loja": 6,                               |
| "precozona": 0,                          |
| "tabelaiva": 0,                          |
| }                                        |
|                                          |
| }                                        |

#### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"salezone"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## <span id="page-148-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 149/214

![](_page_148_Picture_17.jpeg)

![](_page_148_Picture_18.jpeg)

![](_page_149_Picture_0.jpeg)

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "salezone" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                        |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"salezone":[<br>] | {"codigo": 3, "descricao": "Interno", },<br>{"codigo": 4, "descricao": "Zona 1",} |
|-------------------------|-----------------------------------------------------------------------------------|
| ()                      |                                                                                   |

<span id="page-149-0"></span>**Note**: See information about listings.

## **Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| salezone [lastupdate] | YES      | datetime | Verification Timestamp. |

### Example request using JSON:

![](_page_149_Figure_12.jpeg)

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 150/214

![](_page_150_Picture_0.jpeg)

## Responses:

| Response Code                       | Description                                                                                                                                                          |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "salezone" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

#### <span id="page-150-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| salezone [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { |                                                      |
|---|------------------------------------------------------|
| } | "salezone":{"lastupdate": "2012-01-01 00:01:01.001"} |

## **Note**: See information about listings.

## Responses:

| Response Code                       | Description                                                                                                                                                             |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "salezone"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                         |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 151/214

![](_page_150_Picture_17.jpeg)

![](_page_150_Picture_18.jpeg)

![](_page_151_Picture_0.jpeg)

## <span id="page-151-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| salezone | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

# <span id="page-151-1"></span>**Interface::Signeddocumentscounts**

Interface responsible for processing all Requests concerning instances of *signeddocumentscount*. Gives information about the number of documents (invoice documents) that were created using the ZS API.

Model Entities: *Signeddocumentscount*

## <span id="page-151-2"></span>**Action::***getInstance*

Returns an instance of the Model Entity - containing information about the current number of documents that were created by the API for the year/month the request is made.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 152/214

![](_page_151_Picture_18.jpeg)

![](_page_151_Picture_19.jpeg)

![](_page_152_Picture_0.jpeg)

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty).

### Responses:

| Response Code                       | Description                                                                                                                                                              |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instance is returned in the Response inside the attribute<br>"signeddocumentscount" of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instance of this Model Entity was found.                                                                                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()                                                                                      |
|-----------------------------------------------------------------------------------------|
| "signeddocumentscount":                                                                 |
| {"month": 11, "year": 2018, "invoicedocuments": 21, "wokingdocuments": 2, "lastupdate": |
| "2018-11-12 15:16:10.087"}                                                              |
| ()                                                                                      |

# <span id="page-152-0"></span>*Interface::Stores*

Interface responsible for processing all Requests concerning instances of*: store*.

Model Entity: *Store*

Related Model Entities: *StoreSettings* 

## <span id="page-152-1"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 153/214

![](_page_152_Picture_19.jpeg)

![](_page_153_Picture_0.jpeg)

| Argument       | Required | Type    | Description |
|----------------|----------|---------|-------------|
| store [codigo] | YES      | integer | Store ID.   |

#### Example request using JSON:

| {          |
|------------|
| "store":{  |
| "codigo":2 |
| }          |
| }          |

#### Responses:

| Response Code                       | Description                                                                                                                                                      |  |  |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "store" of type <model entity=""> - see document<br/>for the model entity structure.</model> |  |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                            |  |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                               |  |  |

## <span id="page-153-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

**Response Code Description**

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 154/214

![](_page_153_Picture_17.jpeg)

![](_page_154_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "store"<br>of type Array - see document for the<br>model entity structure. |  |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                           |  |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                        |  |  |

Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"store":[
         {"codigo":1,"descricao":"Loja Amadora"},
         {"codigo":2,"descricao":"Loja Braga"}
         ]
(...)
```
**Note**: See information about listings.

#### <span id="page-154-0"></span>**Action::***getInstanceWithSettings*

Returns the instance of the requested Model Entity with the property *StoreSettings* populated with an Array of *StoreSettings* instances- see the Model Entity Structure of *StoreSettings*.

Arguments:

| Argument       | Required | Type    | Description |
|----------------|----------|---------|-------------|
| store [codigo] | YES      | integer | Store ID.   |

| Example request using JSON:            |  |
|----------------------------------------|--|
| {<br>"store":{<br>"codigo":2<br>}<br>} |  |

Responses:

| Response Code<br>Description |  |
|------------------------------|--|
|------------------------------|--|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 155/214

![](_page_154_Picture_17.jpeg)

![](_page_154_Picture_18.jpeg)

![](_page_155_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "store" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                               |

#### <span id="page-155-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be updated in the database.

**Note:** Only the morada (address) and descricao (description) fields can be changed.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| store    | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-155-1"></span>**Interface::Subcategories**

Interface responsible for processing all Requests concerning instances of product's subcategories - *subcategory*.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 156/214

![](_page_155_Picture_17.jpeg)

![](_page_155_Picture_18.jpeg)

![](_page_156_Picture_0.jpeg)

## Model Entities: *Subcategory*

## <span id="page-156-0"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument    | Required | Type  | Description                                                   |
|-------------|----------|-------|---------------------------------------------------------------|
| subcategory | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| subcategory [codigo] | YES | integer | Subcategory ID. |
|----------------------|-----|---------|-----------------|
|----------------------|-----|---------|-----------------|

#### Example request using JSON:

```
{
"subcategory":[
         {"codigo":1},
         {"codigo":2}
         ]
}
```
## Responses:

| Response Code                                   | Description                                                                                                                                                                                                                       |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "subcategory" of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 157/214

![](_page_156_Picture_18.jpeg)

![](_page_156_Picture_19.jpeg)

![](_page_157_Picture_0.jpeg)

## <span id="page-157-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument             | Required | Type    | Description     |
|----------------------|----------|---------|-----------------|
| subcategory [codigo] | YES      | integer | Subcategory ID. |

Example request using JSON:

```
{
"subcategory":{
         "codigo":2
         }
}
```
#### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "subcategory"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

#### <span id="page-157-1"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Responses:                       |                                         |  |         |
|----------------------------------|-----------------------------------------|--|---------|
| Response Code                    | Description                             |  |         |
| Zone Soft - 2024 www.zonesoft.pt | ZSAPI v3 - Integration Manual, Jan 2024 |  | 158/214 |
|                                  |                                         |  |         |
|                                  |                                         |  |         |

![](_page_158_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "subcategory"<br>of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                              |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()              |                                                                                                          |
|-----------------|----------------------------------------------------------------------------------------------------------|
| "subcategory":[ |                                                                                                          |
|                 | {"codigo":1,"descricao":"C/ gás","categoria": 1,},<br>{"codigo":2,"descricao":"S/ gás", "categoria": 1,} |
| ]               |                                                                                                          |
| ()              |                                                                                                          |

**Note**: See information about listings.

## <span id="page-158-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp.

## Arguments:

| Argument                 | Required | Type     | Description             |
|--------------------------|----------|----------|-------------------------|
| subcategory [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

| } |
|---|
|---|

#### Responses:

| Response Code | Description |
|---------------|-------------|
|---------------|-------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 159/214

![](_page_159_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "subcategory" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                         |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |  |

### <span id="page-159-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument                 | Required | Type     | Description             |
|--------------------------|----------|----------|-------------------------|
| subcategory [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

```
"subcategory":{"lastupdate": "2012-01-01 00:01:01.001"}
```
#### **Note**: See information about listings.

Responses:

| Response Code                       | Description                                                                                                                                                                |  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "subcategory"<br>of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                            |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |  |

## <span id="page-159-1"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 160/214

![](_page_159_Picture_18.jpeg)

![](_page_159_Picture_19.jpeg)

![](_page_160_Picture_0.jpeg)

#### Arguments:

| Argument    | Required | Type       | Description                                                   |
|-------------|----------|------------|---------------------------------------------------------------|
| subcategory | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

### Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-160-0"></span>*Interface::Subfamilies*

Interface responsible for processing all Requests concerning instances of product' subfamilies - *subfamilies*.

Model Entity: *Subfamily* 

## <span id="page-160-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

## Arguments:

| Argument  | Required | Type       | Description                                                   |
|-----------|----------|------------|---------------------------------------------------------------|
| subfamily | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 161/214

![](_page_160_Picture_18.jpeg)

![](_page_160_Picture_19.jpeg)

![](_page_161_Picture_0.jpeg)

### Each instance inside the Array must obey the following structure:

| subfamily [codigo] | YES | integer | Subfamily ID. |
|--------------------|-----|---------|---------------|
|--------------------|-----|---------|---------------|

#### Example request using JSON:

```
{
"subfamily":[
         {"codigo":11},
         {"codigo":12}
         ]
}
```
## Responses:

| Response Code                                   | Description                                                                                                                                                                                                          |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All instances are returned in the Response inside the<br>attribute "subamily" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                               |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                   |

**Note**: Only can be removed instances of the Model Entity that are not associated with transactions.

#### <span id="page-161-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

### Arguments:

| Argument           | Required | Type    | Description   |
|--------------------|----------|---------|---------------|
| subfamily [codigo] | YES      | integer | Subfamily ID. |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 162/214

![](_page_161_Picture_18.jpeg)

![](_page_161_Picture_19.jpeg)

![](_page_162_Picture_0.jpeg)

{ "subfamily":{ "codigo":2 } }

### Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"subfamily"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

#### <span id="page-162-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

## Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "subfamily" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"subfamily":[ |                                                                                      |
|---------------------|--------------------------------------------------------------------------------------|
|                     | {"codigo":1,"descricao":"Entradas",]},<br>{"codigo":2"descricao":"Acompanhamentos",} |
| ]<br>()             |                                                                                      |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 163/214

![](_page_162_Picture_17.jpeg)

![](_page_163_Picture_0.jpeg)

**Note**: See information about listings.

## <span id="page-163-0"></span>**Action::***getInstancesFromFamily*

Returns a list (*Array*) containing all instances of the SubFamily Entity of a Family.

Arguments:

| Argument            | Required | Type    | Description |
|---------------------|----------|---------|-------------|
| subfamily [familia] | YES      | integer | Family ID.  |

Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "subfamily" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | Não foram encontradas Sub Famílias.                                                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_163_Figure_9.jpeg)

## <span id="page-163-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp.

## Arguments:

| Argument               | Required | Type     | Description             |
|------------------------|----------|----------|-------------------------|
| subfamily [lastupdate] | YES      | datetime | Verification Timestamp. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 164/214

![](_page_163_Picture_19.jpeg)

![](_page_163_Picture_20.jpeg)

![](_page_164_Picture_0.jpeg)

{

}

## Example request using JSON:

"subfamily":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "subfamily" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

### <span id="page-164-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument               | Required | Type     | Description             |
|------------------------|----------|----------|-------------------------|
| subfamily [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"subfamily":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                      | Description                                                                                                                                                             |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)         | Instances are returned in the Response inside the<br>attribute "subamily"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204) | No instances of this Model Entity were found to<br>synchronize.                                                                                                         |

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 165/214

![](_page_164_Picture_18.jpeg)

![](_page_164_Picture_19.jpeg)

![](_page_165_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"subfamily":[ |                                                                                                                         |
|---------------------|-------------------------------------------------------------------------------------------------------------------------|
|                     | {"codigo":1,"descricao":"Entradas","frontoffice":1,"posicaofront":100,"posicaoprint":1,"fu<br>ndo":1,"letra":1,},       |
|                     | {"codigo":2"descricao":"Acompanhamentos","frontoffice":1,"posicaofront":102,"posicaop<br>rint":12,"fundo":1,"letra":1,} |
| ]<br>()             |                                                                                                                         |

**Note**: See information about listings.

## <span id="page-165-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument  | Required | Type       | Description                                                   |
|-----------|----------|------------|---------------------------------------------------------------|
| subfamily | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-165-1"></span>**Action::***setFullSync*

Mark all Model Entities to be synchronized.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 166/214

![](_page_165_Picture_21.jpeg)

![](_page_166_Picture_0.jpeg)

| Responses:                           |                                                                                                          |
|--------------------------------------|----------------------------------------------------------------------------------------------------------|
| Response Code                        | Description                                                                                              |
| StatusCode::ZSAPI_OK (200)           | In Response, an (empty) instance of type <model entity=""><br/>inside the attribute "subfamily".</model> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.          |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                       |

## <span id="page-166-0"></span>**Interface::Suppliers**

Interface responsible for processing all Requests concerning instances of *supplier*.

Model Entities: *Supplier* 

#### <span id="page-166-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| supplier | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| supplier [codigo] | YES | integer | Supplier ID. |
|-------------------|-----|---------|--------------|

### Example request using JSON:

| {              |  |  |
|----------------|--|--|
| "supplier":[   |  |  |
| {"codigo":11}, |  |  |
| {"codigo":12}  |  |  |
| ]              |  |  |
| }              |  |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 167/214

![](_page_167_Picture_0.jpeg)

| Responses:                                      |                                                                                                                                                                                                                                      |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Response Code                                   | Description                                                                                                                                                                                                                          |
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"supplier"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                               |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                   |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-167-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument          | Required | Type    | Description  |
|-------------------|----------|---------|--------------|
| supplier [codigo] | YES      | integer | Supplier ID. |

## Example request using JSON:

| {            |  |  |  |
|--------------|--|--|--|
| "supplier":{ |  |  |  |
| "codigo":2   |  |  |  |
| }            |  |  |  |
| }            |  |  |  |

#### Responses:

| Response Code                      | Description                                                                                                                                                               |
|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)         | The instance is returned in the Response<br>inside the<br>attribute<br>"supplier"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204) | The requested instance was not found.                                                                                                                                     |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 168/214

![](_page_167_Picture_16.jpeg)

![](_page_167_Picture_17.jpeg)

![](_page_168_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## <span id="page-168-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                             |  |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "supplier"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                           |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                      |  |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"supplier":[ |                                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------------|
|                    | {"codigo":12,"nome":"André Schneider","morada":"",()},<br>{"codigo":11,"nome":"Zone Soft","morada":"",()} |
| ]<br>()            |                                                                                                           |

**Note**: See information about listings.

## <span id="page-168-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| supplier [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 169/214

![](_page_169_Picture_0.jpeg)

{ }

"supplier":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                                          |  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "supplier" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                      |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |  |

### <span id="page-169-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument              | Required | Type     | Description             |
|-----------------------|----------|----------|-------------------------|
| supplier [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

```
{
        "supplier":{"lastupdate": "2012-01-01 00:01:01.001"}
}
```
### **Note**: See information about listings.

### Responses:

| Response Code                      | Description                                                                                                                                                             |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)         | Instances are returned in the Response inside the<br>attribute "supplier"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204) | No instances of this Model Entity were found to<br>synchronize.                                                                                                         |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 170/214

![](_page_169_Picture_19.jpeg)

![](_page_169_Picture_20.jpeg)

![](_page_170_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## <span id="page-170-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| supplier | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-170-1"></span>**Interface::Tablemovements**

Interface responsible for processing all Requests concerning instances of table movements *- tablemovement*.

Model Entities: *Tablemovement*

<span id="page-170-2"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 171/214

![](_page_171_Picture_0.jpeg)

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "tablemovement" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| () |                   |                                                                                   |
|----|-------------------|-----------------------------------------------------------------------------------|
|    | "tablemovement":[ |                                                                                   |
|    |                   | {"data":"2015-04-01", "pessoas": 1,()},<br>{"data":"2015-04-01","pessoas": 21,()} |
|    | ]                 |                                                                                   |
| () |                   |                                                                                   |

**Note**: See information about listings.

#### <span id="page-171-0"></span>**Action::***getTableDetails*

Returns a list (*Array*) containing part of the instances of the Model Entity.

Arguments:

| Argument                | Required | Type   | Description |
|-------------------------|----------|--------|-------------|
| tablemovement [início ] | YES      | String | Start date  |
| tablemovement [fim]     | YES      | String | End date    |

## Example request using JSON:

| { |                         |
|---|-------------------------|
|   | "tablemovement": {      |
|   | "início ":"2014-01-01", |
|   | "fim":"2014-01-31"      |
|   | }                       |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 172/214

![](_page_172_Picture_0.jpeg)

}

Responses:

| Response Code                       | Description                                                                                                                                                               |  |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "tablemovement" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                             |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |  |

Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

![](_page_172_Figure_5.jpeg)

## <span id="page-172-0"></span>**Interface::Taxes**

Interface responsible for processing all Requests concerning instances of taxes - *tax*.

Model Entities: *Tax*

## <span id="page-172-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| tax      | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 173/214

![](_page_172_Picture_18.jpeg)

![](_page_172_Picture_19.jpeg)

![](_page_173_Picture_0.jpeg)

#### Each instance inside the Array must obey the following structure:

| tax [codigo] | YES | integer | Tax ID. |
|--------------|-----|---------|---------|
|              |     |         |         |

#### Example request using JSON:

| {       |                |
|---------|----------------|
| "tax":[ |                |
|         | {"codigo":11}, |
|         | {"codigo":12}  |
| ]       |                |
| }       |                |

#### Responses:

| Response Code                                   | Description                                                                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All instances are returned in the Response inside the<br>attribute<br>"tax"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                    |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-173-0"></span>**Action::***getActiveInstances*

Returns a list (*Array*) of **all** active instances.

Arguments: Optional to use the arguments for the listings.

Responses:

| Response Code | Description |
|---------------|-------------|
|---------------|-------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 174/214

![](_page_174_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "tax"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                 |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"tax":[ |                                                            |
|---------------|------------------------------------------------------------|
|               | {"codigo":1,"descricao":"IVA 23%","factor":23,"activa":1}, |
| ]             | {"codigo":3,"descricao":"IVA 5%","factor":5,"activa":1}    |
| ()            |                                                            |

**Note**: See information about listings.

#### <span id="page-174-0"></span>**Action::***getInstance*

#### Returns the requested Model Entity instance.

Arguments:

| Argument     | Required | Type    | Description |
|--------------|----------|---------|-------------|
| tax [codigo] | YES      | integer | Tax ID.     |

#### Example request using JSON:

| {       |            |  |
|---------|------------|--|
| "tax":{ |            |  |
|         | "codigo":2 |  |
|         |            |  |
|         | }          |  |
| }       |            |  |

#### Responses:

| Response Code              | Description                                                                                                                                                       |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | The instance is returned in the Response<br>inside the<br>attribute "tax"<br>of type <model entity=""> - see document<br/>for the model entity structure.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 175/214

![](_page_174_Picture_18.jpeg)

![](_page_174_Picture_19.jpeg)

![](_page_175_Picture_0.jpeg)

| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found. |
|-------------------------------------|---------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                    |

#### <span id="page-175-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                        |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "tax"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                 |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"tax":[ |   |                                                                                                                         |
|---------------|---|-------------------------------------------------------------------------------------------------------------------------|
|               |   | {"codigo":1,"descricao":"IVA 23%","factor":23,"activa":1},<br>{"codigo":2,"descricao":"IVA 16%","factor":16,"activa":0} |
| ()            | ] |                                                                                                                         |

<span id="page-175-1"></span>**Note**: See information about listings.

#### **Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 176/214

![](_page_176_Picture_0.jpeg)

| Argument         | Required | Type     | Description             |
|------------------|----------|----------|-------------------------|
| tax [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { |                                                 |  |
|---|-------------------------------------------------|--|
| } | "tax":{"lastupdate": "2012-01-01 00:01:01.001"} |  |

#### Responses:

| Response Code                                                                                                                                                                                          | Description                                                                                     |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)<br>Instances are returned in the Response<br>inside the<br>attribute<br>"tax"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |                                                                                                 |
| StatusCode::ZSAPI_NO_CONTENT (204)                                                                                                                                                                     | No instances of the Model Entity were found - Ensure that<br>there are records in the database. |
| StatusCode::ZSAPI_BAD_REQUEST (400)                                                                                                                                                                    | Request malformed.                                                                              |

#### <span id="page-176-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument         | Required | Type     | Description             |
|------------------|----------|----------|-------------------------|
| tax [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { | "tax":{"lastupdate": "2012-01-01 00:01:01.001"} |  |
|---|-------------------------------------------------|--|
| } |                                                 |  |

#### Responses:

| Response Code<br>Description |
|------------------------------|
|------------------------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 177/214

![](_page_176_Picture_20.jpeg)

![](_page_177_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "tax"<br>of type Array<br><model entity="">- see<br/>document for the model entity structure.</model> |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                   |

**Note**: See information about listings.

#### <span id="page-177-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| tax      | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

<span id="page-177-1"></span>**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## **Action::***setFullSync*

Mark all Model Entities to be synchronized.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 178/214

![](_page_177_Picture_18.jpeg)

![](_page_178_Picture_0.jpeg)

#### Responses:

| Response Code                        | Description                                                                                            |  |
|--------------------------------------|--------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "tax".</model<br> |  |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.        |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                     |  |

#### <span id="page-178-0"></span>**Action::***setInstancesAsInactive*

Processes an Array of instances of the Model Entity to be marked as inactive.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| tax      | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Cada instância Tax dentro do Array deve obedecer à seguinte estrutura:

| tax [codigo] | YES | integer | Tax ID. |
|--------------|-----|---------|---------|
|              |     |         |         |

#### Example request using JSON:

{ "tax":[ {"codigo":11}, {"codigo":12} ] }

#### Responses:

| Response Code              | Description                                                                                                                                                                 |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | As instâncias do pedido são retornadas na Response<br>inside the attribute "tax" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 179/214

![](_page_178_Picture_18.jpeg)

![](_page_178_Picture_19.jpeg)

![](_page_179_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | Ocorreu um erro ao tentar processar pelo menos uma<br>das instâncias.<br>A(s) instância(s) com erro não foi(foram) processada(s).<br>You should check the received message. |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                          |

## <span id="page-179-0"></span>*Interface***::Technicalcards**

Interface responsible for processing all Requests concerning instances of product's techical cards *- technicalcard*.

Model Entities: *Technicalcard*

Related Model Entities: *Technicalcardingredient, Technicalcardpreparation*

#### <span id="page-179-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

#### Arguments:

| Argument      | Required | Type  | Description                                                   |
|---------------|----------|-------|---------------------------------------------------------------|
| technicalcard | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Each instance inside the Array must obey the following structure:

| technicalcard [codigo] | YES | integer | Technicalcard ID. |
|------------------------|-----|---------|-------------------|
|------------------------|-----|---------|-------------------|

## Example request using JSON:

| {<br>"technicalcard":[             |  |  |
|------------------------------------|--|--|
| {"codigo":1},<br>{"codigo":2}<br>] |  |  |
| }                                  |  |  |

## Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 180/214

![](_page_180_Picture_0.jpeg)

| Response Code                                   | Description                                                                                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute<br>"technicalcard"<br>of type<br>Array <model entity=""> - see document for the model entity<br/>structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                         |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-180-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument               | Required | Type    | Description       |
|------------------------|----------|---------|-------------------|
| technicalcard [codigo] | YES      | integer | Technicalcard ID. |

## Example request using JSON:

```
{
"technicalcard":{
         "codigo":2
         }
}
```
#### Responses:

| Response Code                      | Description                                                                                                                                                                 |
|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)         | The instance is returned in the Response<br>inside the<br>attribute "technicalcard"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204) | The requested instance was not found.                                                                                                                                       |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 181/214

![](_page_180_Picture_16.jpeg)

![](_page_180_Picture_17.jpeg)

![](_page_181_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## <span id="page-181-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                               |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "technicalcard" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

(...) "technicalcard":[ {"codigo":1,"empcriacao":1,(...)}, {"codigo":2,"empcriacao":1,(...)} ] (...)

**Note**: See information about listings.

## <span id="page-181-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

Arguments:

| Argument                   | Required | Type     | Description             |
|----------------------------|----------|----------|-------------------------|
| technicalcard [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 182/214

![](_page_181_Picture_21.jpeg)

![](_page_181_Picture_22.jpeg)

![](_page_182_Picture_0.jpeg)

{ }

"technicalcard":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                                                               |  |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "technicalcard" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                           |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                        |  |

### <span id="page-182-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument                      | Required | Type     | Description             |
|-------------------------------|----------|----------|-------------------------|
| technicalcard<br>[lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"technicalcard":{"lastupdate": "2012-01-01 00:01:01.001"}

## **Note**: See information about listings.

## Responses:

| Response Code              | Description                                                                                                                                                               |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200) | Instances are returned in the Response inside the<br>attribute "technicalcard" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 183/214

![](_page_182_Picture_19.jpeg)

![](_page_182_Picture_20.jpeg)

![](_page_183_Picture_0.jpeg)

| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize. |
|-------------------------------------|-----------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                              |

#### <span id="page-183-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument      | Required | Type       | Description                                                   |
|---------------|----------|------------|---------------------------------------------------------------|
| technicalcard | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-183-1"></span>*Interface::***Tellers**

Interface responsible for processing all Requests concerning instances of tellers - *teller*.

Model Entities: *Teller* 

### <span id="page-183-2"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 184/214

![](_page_183_Picture_20.jpeg)

![](_page_184_Picture_0.jpeg)

## Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| teller   | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Each instance inside the Array must obey the following structure:

## Example request using JSON:

| {          |               |  |  |
|------------|---------------|--|--|
| "teller":[ |               |  |  |
|            | {"codigo":1}, |  |  |
|            | {"codigo":2}  |  |  |
|            | ]             |  |  |
| }          |               |  |  |

## Responses:

| Response Code                                   | Description                                                                                                                                                                                                                |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "teller" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                     |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                         |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

## <span id="page-184-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 185/214

![](_page_184_Picture_17.jpeg)

![](_page_184_Picture_18.jpeg)

![](_page_185_Picture_0.jpeg)

## Arguments:

| Argument        | Required | Type    | Description |
|-----------------|----------|---------|-------------|
| teller [codigo] | YES      | integer | Teller ID.  |

#### Example request using JSON:

```
{
"teller":{
           "codigo":2
           }
}
```
## Responses:

| Response Code                       | Description                                                                                                                                                       |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "teller" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                |

### <span id="page-185-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "teller"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 186/214

![](_page_185_Picture_17.jpeg)

![](_page_185_Picture_18.jpeg)

![](_page_186_Picture_0.jpeg)

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:* (...) "teller":[ {"codigo":1,"descricao":"Caixa 1º","loja":1,...}, {"codigo":2,"descricao":"Caixa 2","loja":1,...} ] (...)

**Note**: See information about listings.

### <span id="page-186-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

#### Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| teller [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"teller":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                                                              |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute<br>"teller"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |

## <span id="page-186-1"></span>**Action::***getInstancesToSync*

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 187/214

![](_page_186_Picture_18.jpeg)

![](_page_187_Picture_0.jpeg)

{

}

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

Arguments:

| Argument            | Required | Type     | Description             |
|---------------------|----------|----------|-------------------------|
| teller [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

"teller":{"lastupdate": "2012-01-01 00:01:01.001"}

#### **Note**: See information about listings.

Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "teller"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

#### <span id="page-187-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

## Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| teller   | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

Responses:

| Response Code | Description |
|---------------|-------------|
|---------------|-------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 188/214

![](_page_187_Picture_20.jpeg)

![](_page_187_Picture_21.jpeg)

![](_page_188_Picture_0.jpeg)

| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-188-0"></span>*Interface::***Timeregisters**

Interface responsible for processing all Requests concerning instances of employees time register - *timeregister*.

#### Model Entities: *Timeregister*

#### <span id="page-188-1"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

#### Arguments:

| Argument              | Required | Type    | Description |
|-----------------------|----------|---------|-------------|
| timeregister [codigo] | YES      | integer | Type ID.    |

## Example request using JSON:

```
{
"timeregister":{
         "datahora": "2012-02-27 15:29:57",
         "sentido": 1,
         "empid": 1
         }
}
```
#### Responses:

| Response Code | Description |
|---------------|-------------|
|---------------|-------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 189/214

![](_page_188_Picture_20.jpeg)

![](_page_189_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "timeregister"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

#### <span id="page-189-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

#### Responses:

| Response Code                       | Description                                                                                                                                                              |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "timeregister" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"timeregister":[ |                                                                                                                                                             |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                        | {"datahora": "2012-02-27 15:29:57", "dataval": "2012-02-27", "diasemana": },<br>{"datahora": "2012-02-27 08:29:57", "dataval": "2012-02-27", "diasemana": } |
| ]<br>()                |                                                                                                                                                             |

**Note**: See information about listings.

## <span id="page-189-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 190/214

![](_page_189_Picture_18.jpeg)

![](_page_189_Picture_19.jpeg)

![](_page_190_Picture_0.jpeg)

| Argument                  | Required | Type     | Description             |
|---------------------------|----------|----------|-------------------------|
| timeregister [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { |                                                          |
|---|----------------------------------------------------------|
|   | "timeregister":{"lastupdate": "2012-01-01 00:01:01.001"} |
| } |                                                          |

### Responses:

| Response Code                       | Description                                                                                                                                                              |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "timeregister" of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                          |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |

#### <span id="page-190-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument                  | Required | Type     | Description             |
|---------------------------|----------|----------|-------------------------|
| timeregister [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

| { | "timeregister":{"lastupdate": "2012-01-01 00:01:01.001"} |
|---|----------------------------------------------------------|
| } |                                                          |

#### **Note**: See information about listings.

|  | Responses:                       | Description |                                         |  |         |
|--|----------------------------------|-------------|-----------------------------------------|--|---------|
|  | Response Code                    |             |                                         |  |         |
|  | Zone Soft - 2024 www.zonesoft.pt |             | ZSAPI v3 - Integration Manual, Jan 2024 |  | 191/214 |
|  |                                  |             |                                         |  |         |
|  |                                  |             |                                         |  |         |

![](_page_191_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "timeregister"<br>of type Array <model entity=""> -<br/>see document for the model entity structure.</model> |  |  |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                             |  |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                          |  |  |

## <span id="page-191-0"></span>*Interface::***Types**

Interface responsible for processing all Requests concerning instances of family types *type*.

Model Entities: *Type* 

### <span id="page-191-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument | Required | Type  | Description                                                   |
|----------|----------|-------|---------------------------------------------------------------|
| type     | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Each instance inside the Array must obey the following structure:

| type [codigo]<br>YES<br>integer<br>Type ID. |  |
|---------------------------------------------|--|
|---------------------------------------------|--|

#### Example request using JSON:

| {<br>"type":[<br>{"codigo":1},<br>{"codigo":2}<br>]<br>} |  |  |
|----------------------------------------------------------|--|--|
|                                                          |  |  |

Responses:

| Response Code<br>Description |
|------------------------------|
|------------------------------|

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 192/214

![](_page_191_Picture_20.jpeg)

![](_page_191_Picture_21.jpeg)

![](_page_192_Picture_0.jpeg)

| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "type" of type Array <model entity=""><br/>- see document for the model entity structure.</model> |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                       |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-192-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

Arguments:

| Argument      | Required | Type    | Description |
|---------------|----------|---------|-------------|
| type [codigo] | YES      | integer | Type ID.    |

#### Example request using JSON:

| {          |  |
|------------|--|
| "type":{   |  |
| "codigo":2 |  |
| }          |  |
| }          |  |

Responses:

| Response Code                       | Description                                                                                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "type" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                              |

## <span id="page-192-1"></span>**Action::***getInstances*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 193/214

![](_page_192_Picture_17.jpeg)

![](_page_192_Picture_18.jpeg)

![](_page_193_Picture_0.jpeg)

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                      |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "type" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                               |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"type":[ |                                                                         |
|----------------|-------------------------------------------------------------------------|
|                | {"codigo":1,"descricao":"Type 1"},<br>{"codigo":2,"descricao":"Type 2"} |
| ]<br>()        |                                                                         |

**Note**: See information about listings.

## <span id="page-193-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument          | Required | Type     | Description             |
|-------------------|----------|----------|-------------------------|
| type [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

{ "type":{"lastupdate": "2012-01-01 00:01:01.001"} }

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 194/214

![](_page_194_Picture_0.jpeg)

## Responses:

| Response Code                       | Description                                                                                                                                                            |  |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute<br>"type"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                        |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                     |  |

#### <span id="page-194-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument          | Required | Type     | Description             |
|-------------------|----------|----------|-------------------------|
| type [lastupdate] | YES      | datetime | Verification Timestamp. |

#### Example request using JSON:

{ "type":{"lastupdate": "2012-01-01 00:01:01.001"} }

## **Note**: See information about listings.

## Responses:

| Response Code                       | Description                                                                                                                                                         |  |  |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|--|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "type"<br>of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |  |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                                                     |  |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                  |  |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 195/214

![](_page_194_Picture_17.jpeg)

![](_page_194_Picture_18.jpeg)

![](_page_195_Picture_0.jpeg)

## <span id="page-195-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| type     | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

## Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

# <span id="page-195-1"></span>*Interface::Units*

Interface responsible for processing all Requests concerning instances of products' units - *unit*.

## Model Entity: *Unit*

## <span id="page-195-2"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 196/214 Arguments: **Argument Required Type Description**

![](_page_196_Picture_0.jpeg)

| unit | YES | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |
|------|-----|------------|---------------------------------------------------------------|
|------|-----|------------|---------------------------------------------------------------|

#### Each instance inside the Array must obey the following structure:

| unit [codigo] | YES | integer | Unit ID. |
|---------------|-----|---------|----------|
|---------------|-----|---------|----------|

#### Example request using JSON:

| {<br>"unit":[ |                |
|---------------|----------------|
|               | {"codigo":11}, |
|               | {"codigo":12}  |
|               | ]              |
| }             |                |

#### Responses:

| Response Code                                   | Description                                                                                                                                                                              |  |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All instances are returned in the Response inside the<br>attribute "unit"<br>of type Array - see document for the<br>model entity structure. |  |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                   |  |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                       |  |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

### <span id="page-196-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

## Arguments:

| Argument      | Required | Type    | Description |
|---------------|----------|---------|-------------|
| unit [codigo] | YES      | integer | Unit ID.    |

### Example request using JSON:

#### **Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 197/214

![](_page_196_Picture_19.jpeg)

![](_page_196_Picture_20.jpeg)

![](_page_197_Picture_0.jpeg)

| {        |                 |
|----------|-----------------|
| "unit":{ |                 |
|          | "codigo":2<br>} |
| }        |                 |

### Responses:

| Response Code                       | Description                                                                                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "unit" of type <model entity=""> - see document<br/>for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                           |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                              |

#### <span id="page-197-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

### Responses:

| Response Code                       | Description                                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "unit"<br>of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                            |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                       |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

| ()<br>"unit":[ |                                                                          |
|----------------|--------------------------------------------------------------------------|
|                | {"codigo":1,"descricao":"Unidade"},<br>{"codigo":2,"descricao":"Pack 6"} |
| ]<br>()        |                                                                          |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 198/214

![](_page_198_Picture_0.jpeg)

{

}

**Note**: See information about listings.

## <span id="page-198-0"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

## Arguments:

| Argument          | Required | Type     | Description             |
|-------------------|----------|----------|-------------------------|
| unit [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"unit":{"lastupdate": "2012-01-01 00:01:01.001"}

## Responses:

| Response Code                       | Description                                                                                                                                                        |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "unit" of type Array <model entity=""> - consultar<br/>documento sobre estrutura da entidad</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                 |

## <span id="page-198-1"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

## Arguments:

| Argument          | Required | Type     | Description             |
|-------------------|----------|----------|-------------------------|
| unit [lastupdate] | YES      | datetime | Verification Timestamp. |

Example request using JSON:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 199/214

![](_page_198_Picture_20.jpeg)

![](_page_198_Picture_21.jpeg)

![](_page_199_Picture_0.jpeg)

{

}

"unit":{"lastupdate": "2012-01-01 00:01:01.001"}

#### Responses:

| Response Code                       | Description                                                                                                                              |
|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "unit"<br>of type Array - see document for the<br>model entity structure. |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize.                                                                          |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                       |

#### <span id="page-199-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

#### Arguments:

| Argument | Required | Type       | Description                                                   |
|----------|----------|------------|---------------------------------------------------------------|
| unity    | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Example request using JSON:

{ "unit": [ {"codigo":132,"descricao":"NovaUnidade2"}, {"codigo":131,"descricao":"NovaUnidade1"} ] }

#### Responses:

| Response Code                   | Description                                 |  |
|---------------------------------|---------------------------------------------|--|
| StatusCode::ZSAPI_CREATED (201) | Instances have been successfully processed. |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 200/214

![](_page_199_Picture_18.jpeg)

![](_page_199_Picture_19.jpeg)

![](_page_200_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

#### <span id="page-200-0"></span>**Action::***setFullSync*

Mark all instances of the Model Entity to be synchronized.

#### Responses:

| Response Code                        | Description                                                                                             |
|--------------------------------------|---------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)           | In the Response, an empty instance of type <model<br>Entity&gt; inside the attribute "unit".</model<br> |
| StatusCode::ZSAPI_NOT_MODIFIED (304) | No instances of the Model Entity were found - Ensure that<br>there are records in the database.         |
| StatusCode::ZSAPI_BAD_REQUEST (400)  | Request malformed.                                                                                      |

## <span id="page-200-1"></span>*Interface::***Versions**

Interface responsible for processing all Requests concerning instances of database versions - *version*.

Both for versions of the local DB and the local application, eg: BD 2016.0.0.1.

## Model Entities: *Version*

<span id="page-200-2"></span>**Action::***getInstance*

Returns the active Model Entity instance for the store in use.

Arguments: **No arguments.**

Responses:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 201/214

![](_page_201_Picture_0.jpeg)

| Response Code                       | Description                                                                                                                                                              |  |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute<br>"version"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |  |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                    |  |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                       |  |

## <span id="page-201-0"></span>*Interface::***Warehouses**

Interface responsible for processing all Requests concerning instances of store's warehouses - *warehouse*.

#### Model Entities: *Warehouse*

#### <span id="page-201-1"></span>**Action::***deleteInstances*

Processes an Array of instances of the Model Entity to be removed from the database.

Arguments:

| Argument  | Required | Type  | Description                                                   |
|-----------|----------|-------|---------------------------------------------------------------|
| warehouse | YES      | Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Each instance inside the Array must obey the following structure:

| warehouse [codigo] | YES | integer | Warehouse ID. |
|--------------------|-----|---------|---------------|
|--------------------|-----|---------|---------------|

### Example request using JSON:

| {<br>"warehouse":[<br>{"codigo":1},<br>{"codigo":2}<br>] |  |
|----------------------------------------------------------|--|
| }                                                        |  |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 202/214

![](_page_202_Picture_0.jpeg)

Responses:

| Response Code                                   | Description                                                                                                                                                                                                                        |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | All instances were successfully removed.<br>All request instances are returned in the Response<br>inside the attribute "warehouse"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error while trying to remove at least one of<br>the instances.<br>Instance(s) with error have not been removed.<br>You should check the received message.                                                             |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                                                 |

**Note**: Only instances of the Model Entity that are not associated with transactions can be removed.

#### <span id="page-202-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

#### Arguments:

| Argument           | Required | Type    | Description   |
|--------------------|----------|---------|---------------|
| warehouse [codigo] | YES      | integer | Warehouse ID. |

## Example request using JSON:

```
{
"warehouse":{
         "codigo":2
         }
}
```
## Responses:

| Response Code                      | Description                                                                                                                                                             |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)         | The instance is returned in the Response<br>inside the<br>attribute "warehouse"<br>of type <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204) | The requested instance was not found.                                                                                                                                   |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 203/214

![](_page_202_Picture_17.jpeg)

![](_page_202_Picture_18.jpeg)

![](_page_203_Picture_0.jpeg)

**StatusCode::***ZSAPI\_BAD\_REQUEST* **(400)** *Request* malformed.

## <span id="page-203-0"></span>**Action::***getInstances*

Returns a list (Array) containing all instances of the Model Entity.

Arguments: The presence of a root element containing an instance of the model\_entity is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "warehouse" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                         |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

## Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

(...) "warehouse":[ {"codigo":1,"descricao":"Geral",...}, {"codigo":2,"descricao":"Cozinha",...} ] (...)

**Note**: See information about listings.

## <span id="page-203-1"></span>**Action::***getInstancesToDelete*

Returns an Array containing all instances of the Model Entity that have been marked for database removal since the given timestamp

### Arguments:

| Argument               | Required | Type     | Description             |
|------------------------|----------|----------|-------------------------|
| warehouse [lastupdate] | YES      | datetime | Verification Timestamp. |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 204/214

![](_page_203_Picture_20.jpeg)

![](_page_203_Picture_21.jpeg)

![](_page_204_Picture_0.jpeg)

{

}

## Example request using JSON:

"warehouse":{"lastupdate": "2012-01-01 00:01:01.001"}

### Responses:

| Response Code                       | Description                                                                                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "warehouse" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of the Model Entity were found - Ensure that<br>there are records in the database.                                                                       |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                    |

### <span id="page-204-0"></span>**Action::***getInstancesToSync*

Returns an Array containing all instances of the Model Entity that have changed at a datetime greater than or equal to the value provided in the request.

#### Arguments:

| Argument               | Required | Type     | Description             |
|------------------------|----------|----------|-------------------------|
| warehouse [lastupdate] | YES      | datetime | Verification Timestamp. |

## Example request using JSON:

"warehouse":{"lastupdate": "2012-01-01 00:01:01.001"}

## **Note**: See information about listings.

| Responses:                 |                                                                                                                                                                       |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Response Code              | Description                                                                                                                                                           |
| StatusCode::ZSAPI_OK (200) | Instances are returned in the Response inside the<br>attribute "warehouse" of type Array <model entity=""> - see<br/>document for the model entity structure.</model> |

{

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 205/214

![](_page_204_Picture_18.jpeg)

![](_page_204_Picture_19.jpeg)

![](_page_205_Picture_0.jpeg)

| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found to<br>synchronize. |
|-------------------------------------|-----------------------------------------------------------------|
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                              |

#### <span id="page-205-0"></span>**Action::***saveInstances*

Processes an Array of instances of the Model Entity to be inserted/updated in the database.

Arguments:

| Argument  | Required | Type       | Description                                                   |
|-----------|----------|------------|---------------------------------------------------------------|
| warehouse | YES      | json Array | An Array of JSON Object<br>of type <model entity="">.</model> |

#### Responses:

| Response Code                                   | Description                                                                                                                                                           |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_CREATED (201)                 | Instances have been successfully processed.                                                                                                                           |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | An error occurred while attempting to write at least one of<br>the instances.<br>The instance(s) with error were not saved.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                    |

**Note**: Each instance of the Model Entity to be processed must conform with the Model Entity structure.

## <span id="page-205-1"></span>*Interface::***Workingdocuments**

Interface responsible for processing all Requests concerning instances of: *workingdocument*.

Access to this interface requires the permission "API working documents" defined in developer.zonesoft.org

Model Entity: *Workingdocument*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 206/214

![](_page_205_Picture_19.jpeg)

![](_page_206_Picture_0.jpeg)

## Related Model Entities: *Sale, Delivery*

**Note: Workingdocument** is a specialization of the Model Entity **Document** for that reason instances of Workingdocument may exist as instances of Document in responses from the Interface::Documents.

Use structure of Document Model Entity as reference.

## **Supported document types: EC**

## <span id="page-206-0"></span>**Action::***getInstance*

Returns the requested Model Entity instance.

## Arguments:

| Argument                    | Required | Type       | Description                                          |
|-----------------------------|----------|------------|------------------------------------------------------|
| workingdocument [doc]       | YES      | string(2)  | The document type ID.                                |
| workingdocument [serie]     | YES      | string(20) | The ID of the document<br>series.                    |
| workingdocument<br>[numero] | YES      | integer    | The document number in<br>for given document series. |

## Example request using JSON:

```
{
"wokingdocument":{
        "numero":"1","doc":"EC","serie":"1L111025"
        }
}
```
### Responses:

| Response Code                       | Description                                                                                                                                                                |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | The instance is returned in the Response<br>inside the<br>attribute "workingdocument" of type <model entity=""> -<br/>see document for the model entity structure.</model> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | The requested instance was not found.                                                                                                                                      |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                         |

<span id="page-206-1"></span>

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 207/214

![](_page_206_Picture_18.jpeg)

![](_page_206_Picture_19.jpeg)

![](_page_207_Picture_0.jpeg)

### **Action::***getInstances*

Returns a list (Array) of complete instances (with their dependent entities) of the Model Entity.

Arguments: The presence of a root element containing an instance of the *model\_entity* is mandatory (even if empty) - optionally, arguments to the listings can be used.

Responses:

| Response Code                       | Description                                                                                                                                                                      |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)          | Instances are returned in the Response inside the<br>attribute "workingdocument"<br>of type Array <model<br>Entity&gt; - see document for the model entity structure.</model<br> |
| StatusCode::ZSAPI_NO_CONTENT (204)  | No instances of this Model Entity were found.                                                                                                                                    |
| StatusCode::ZSAPI_BAD_REQUEST (400) | Request malformed.                                                                                                                                                               |

#### Example of response in *JSON* **StatusCode::***ZSAPI\_OK* **(200)***:*

```
(...)
"workingdocument":[
                 {"numero":"1","doc":"EC","serie":"1L111025"},
                 {"numero":"122","doc":"EC","serie":"1L111025"}
        ]
(...)
```
**Note**: See information about listings.

## <span id="page-207-0"></span>**Action::***saveInstance*

Allows to save an instance of the Model Entity, and sign it with a valid certification key.

If a **Delivery** instance is set on the *workingdocument.delivery* property, that information will be used by our software for delivery management.

Updates are not supported - attempts to save an existing working document will cause a new working document to be created and returned in the response.

![](_page_208_Picture_0.jpeg)

The client at which the document is created for must already exist. If the client does not exist, the document will be issued to the client with id 0 (zero).

## **Note:**

Clients with ids 0 and 1 (zero and one) are reserved by our software applications and will have predefined workflows and behaviours when processing the document - explanation about those behaviours fall outside the scope of this document and API's support channel. Support requests about those behaviours sent to the API's support channel will not be processed.

| Argument                                   | Required  | Type      | Description                                                     |
|--------------------------------------------|-----------|-----------|-----------------------------------------------------------------|
| workingdocument [doc]                      | YES       | string(2) | The document type ID.<br>(EC)                                   |
| workingdocument [cliente]                  | YES       | integer   | The client ID.                                                  |
| workingdocument<br>[ivaincluido]           | YES       | integer   | This field should always be<br>1.                               |
| workingdocument [delivery]                 | NO   null | object    | A JSON Object<br>of type<br><delivery> model entity.</delivery> |
| workingdocument[emp]                       | NO   0    | integer   | Operator ID.                                                    |
| workingdocument<br>[delivery][morada]      | YES       | string    | Address                                                         |
| workingdocument<br>[delivery][dataentrega] | YES       | string    | Delivery date                                                   |
| workingdocument [vendas]                   | YES       | array     | Sales lines                                                     |
| workingdocument<br>[vendas][codigo]        | YES       | integer   | Product ID.                                                     |
| workingdocument<br>[vendas][qtd]           | YES       | float     | Product quantity                                                |
| workingdocument<br>[vendas][punit]         | YES       | float     | Price for Unit of product                                       |
| workingdocument<br>[vendas][desconto]      | YES       | float     | Discount in value                                               |

## Arguments:

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 209/214

![](_page_208_Picture_11.jpeg)

![](_page_208_Picture_12.jpeg)

![](_page_209_Picture_0.jpeg)

| workingdocument<br>[vendas][obs]     | NO     | string  | Remarks/observations |
|--------------------------------------|--------|---------|----------------------|
| workingdocument<br>[vendas][armazem] | NO   1 | integer | Wharehouse ID.       |
| workingdocument<br>[levantamento]    | NO     | string  | Delivery date        |

#### { "workingdocument": { "loja": 1, "doc": "EC", "cliente": 0, "pagamento": 1, "ivaincluido": 1, "vendas": [{ "codigo": 21, "qtd": 1, "punit": 1, "desconto": 0, "obs": "" }, { "codigo": 10, "qtd": 1, "punit": 2, "desconto": 0.50, "obs": "" }], "delivery":{ "morada": "delivery address", "dataentrega": "2018-11-01 04:30:01", "obs": "some extra info", "contacto": "960960960" }, "levantamento": "2018-11-01 04:30:01" }

### Example request using JSON:

### Responses:

| Response Code              | Description             |
|----------------------------|-------------------------|
| StatusCode::ZSAPI_OK (200) | Document has been saved |

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 210/214

![](_page_209_Picture_11.jpeg)

![](_page_209_Picture_12.jpeg)

![](_page_210_Picture_0.jpeg)

| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY | An error occurred while saving the Document. |
|----------------------------------------|----------------------------------------------|
| (422)                                  | You should check the received message.       |
| StatusCode::ZSAPI_BAD_REQUEST (400)    | Request malformed.                           |

#### **Note:**

Upon a successful save the working document is returned in the response and it will have a new property "pdf" that will contain the url for the document's pdf file. The url will be available for 30 days.

### <span id="page-210-0"></span>**Action::***setInstanceAsNulled*

Allows you to nullify an instance of the Model Entity that has been saved by the *saveInstance* method.

Arguments:

| Argument                         | Required | Type      | Description                                          |
|----------------------------------|----------|-----------|------------------------------------------------------|
| workingdocument [doc]            | YES      | string(2) | The document type ID.<br>(EC)                        |
| workingdocument [serie]          | YES      | string    | The ID of the document<br>series.                    |
| workingdocument [numero]         | YES      | integer   | The document number in<br>for given document series. |
| workingdocument<br>[descanulado] | YES      | string    | Reason<br>why<br>document<br>was nullified.          |

#### Example request using JSON:

{ "workingdocument": { "loja": 1, "doc": "EC", "serie": "AP2017L1", "numero": 67, "descanulado": "MOTIVO DA ANULAÇÂO" }

}

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 211/214

![](_page_210_Picture_15.jpeg)

![](_page_210_Picture_16.jpeg)

![](_page_211_Picture_0.jpeg)

Responses:

| Response Code                                   | Description                                                                                   |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (200)                      | Invoice Document was nullified                                                                |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | There was an error nullifying the Working Document.<br>You should check the received message. |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                            |

## <span id="page-211-0"></span>*Interface::***Transferdocuments**

#### <span id="page-211-1"></span>**Action::***saveInstance*

Allows you to use ZSAPI to create a transfer document (doc type 'TA'). If the document is successfully communicated it will be processed to be stored in the database.

Arguments:

| Argument | Required | Type        | Description                                                    |
|----------|----------|-------------|----------------------------------------------------------------|
| document | YES      | JSON object | A JSON Object instance of<br>type <entitymodel>.</entitymodel> |

Responses:

| Response Code                                   | Description                                                                                                                                                                                                     |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (201)                      | The instance was successfully processed. You should<br>check the response code to act accordingly.<br>An instance of ATResponse will be returned - you should<br>see the Model Entity structure for ATResponse. |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | The instance received is not valid.<br>You should check the received message.                                                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                              |

**Note**: Each instance to be processed must conform to the complete structure of the Model Entity.

## <span id="page-211-2"></span>**Action::***cancelInstance*

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 212/214

![](_page_211_Picture_18.jpeg)

![](_page_212_Picture_0.jpeg)

Allows you to use ZSAPI to cancel a transfer document (doc type 'TA'). If the document is successfully communicated it will be processed to be stored in the database.

#### Arguments:

| Argument                       | Required | Type    | Description                                          |
|--------------------------------|----------|---------|------------------------------------------------------|
| transferdocuments[doc]         | YES      | string  | The document type ID.                                |
| transferdocuments[serie]       | YES      | string  | The ID of the document series.                       |
| transferdocuments[numero]      | YES      | integer | The document number in for given<br>document series. |
| transferdocuments[descanulado] | YES      | string  | Reason why the document was<br>nullified.            |

Example request using JSON:

```
{
 "transferdocument": {
 "loja": 1,
 "doc": "TA",
 "serie": "AP2024L1I1",
 "numero": 67,
 "descanulado": "MOTIVO DA ANULAÇÂO"
 }
}
```
#### Responses:

| Response Code                                   | Description                                                                                                                                                                                                     |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (201)                      | The instance was successfully processed. You should<br>check the response code to act accordingly.<br>An instance of ATResponse will be returned - you should<br>see the Model Entity structure for ATResponse. |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | The instance received is not valid.<br>You should check the received message.                                                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                              |

# <span id="page-212-0"></span>*Interface::***Transportdocuments**

**Zone Soft - 2024** [www.zonesoft.pt](http://www.zonesoft.pt) ZSAPI v3 - Integration Manual, Jan 2024 213/214

![](_page_212_Picture_14.jpeg)

![](_page_212_Picture_15.jpeg)

![](_page_213_Picture_0.jpeg)

## <span id="page-213-0"></span>**Action::***saveInstance*

Allows you to use ZSAPI to communicate a transport document (doc type 'GT') to the AT. If the document is successfully communicated it will be processed to be stored in the database.

## Arguments:

| Argument | Required | Type        | Description                                                    |
|----------|----------|-------------|----------------------------------------------------------------|
| document | YES      | JSON object | A JSON Object instance of<br>type <entitymodel>.</entitymodel> |

### Responses:

| Response Code                                   | Description                                                                                                                                                                                                     |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| StatusCode::ZSAPI_OK (201)                      | The instance was successfully processed. You should<br>check the response code to act accordingly.<br>An instance of ATResponse will be returned - you should<br>see the Model Entity structure for ATResponse. |
| StatusCode::ZSAPI_UNPROCESSABLE_ENTITY<br>(422) | The instance received is not valid.<br>You should check the received message.                                                                                                                                   |
| StatusCode::ZSAPI_BAD_REQUEST (400)             | Request malformed.                                                                                                                                                                                              |

**Note**: Each instance to be processed must conform to the complete structure of the Model Entity.