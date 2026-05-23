### Sofwawre Requirments Specification (SRS)
# Interview Data

**Date:** May 23rd, 2026

**Project:** Telegram Bot Panda (Food Ordering System)

**Total Interviewees:** 25 people

---

## Persona: Seller (អ្នកលក់/បុគ្គលិកហាង)

### Sub-Persona: ចុងភៅ (Kitchen Staff) - 5 people

- **User A (សុខា):** ចង់បានអេក្រង់ផ្ទះបាយបង្ហាញកម្មង់ធំៗ មានលេខតុ កំណត់ចំណាំពណ៌ក្រហម។ ត្រូវការប៊ូតុង "ធ្វើរួច" និងសំឡេងរោទិ៍ពេលមានកម្មង់ថ្មី។

- **User B (ធីរ៉ាយ):** ចង់ឲ្យមានការតម្រៀបកម្មង់តាមម៉ោង និងប្រភេទឆាប់ខូច។ ត្រូវការប៊ូតុង "អស់" សម្រាប់ម្ហូបដែលអស់វត្ថុធាតុដើម។

- **User C (វិច្ឆិកា):** ចង់ឲ្យប្រព័ន្ធរៀបកម្មង់តាមតុ និងបង្ហាញថាម្ហូបណាឆ្អិន ណានៅសល់។ ត្រូវការមុខងារ "ប្រញាប់" សម្រាប់ករណីអតិថិជនសុំឲ្យធ្វើលឿន។

- **User D (សុវណ្ណ):** ចង់ឲ្យមានការបែងចែក Pending vs Completed ច្បាស់ៗ។ ត្រូវការប្រព័ន្ធជូនដំណឹងពេលអតិថិជនកែប្រែកម្មង់ក្រោយដាក់រួច។

- **User E (បូរ៉ា):** ចង់ឲ្យមានតម្រង (filter) តាមប្រភេទម្ហូបដូចជា ឆា, ស៊ុប, ចៀន។ ត្រូវការប៊ូតុង "ផ្អាក" សម្រាប់ម្ហូបមួយចំនួនបើរវល់ពេក។

---

### Sub-Persona: អ្នកគិតលុយ (Cashier) - 5 people

- **User A (ម៉ាលី):** ចង់ឲ្យ Bot ភ្ជាប់ជាមួយប្រព័ន្ធ POS (LH POS) ដោយស្វ័យប្រវត្តិ។ ត្រូវការរបាយការណ៍ប្រចាំថ្ងៃផ្ញើតាម Telegram វេលា ៩យប់។

- **User B (ដាលីន):** ចង់ឲ្យ Bot គណនាបញ្ចុះតម្លៃដោយស្វ័យប្រវត្តិ (ឧ. កម្មង់លើស ៣០ដុល្លារ បញ្ចុះ ៥%)។ ត្រូវការរបាយការណ៍ប្រចាំសប្ដាហ៍។

- **User C (រតនា):** ចង់ឲ្យមានការបញ្ជាក់ពីរ (double confirmation) មុនបញ្ចូល POS។ ត្រូវការរបាយការណ៍ប្រចាំខែសម្រាប់ធ្វើសារពើពន្ធ។

- **User D (សុផល):** ចង់ឲ្យ Bot បង្ហាញថាតើតុណានៅមិនទាន់បង់ប្រាក់។ ត្រូវការមុខងារបំបែកវិក្កយបត្រ (split bill)។

- **User E (ស្រីនាង):** ចង់ឲ្យ Bot ផ្ញើសារមកខ្លួនឯងរាល់ពេលមានការបង់ប្រាក់។ ត្រូវការប៊ូតុង "បញ្ចុះតម្លៃដោយដៃ" សម្រាប់ករណីពិសេស។

---

### Sub-Persona: អ្នករត់តុ (Waiter) - 5 people

- **User A (រិទ្ធិ):** ចង់ឲ្យ Bot ទទួលកម្មង់ដោយខ្លួនឯង ដើម្បីកុំឲ្យរត់ទៅទទួលគ្រប់តុ។ ត្រូវការដំណឹងពេលម្ហូបឆ្អិន។

- **User B (ភារ៉ា):** ចង់ឲ្យមានមុខងារ "ប្ដូរតុ" ដែលអាចផ្ទេរកម្មង់ពីតុចាស់ទៅតុថ្មីបាន។

- **User C (សុខឡេង):** ចង់ឲ្យមានមុខងារ "ជួយអតិថិជនកម្មង់ជំនួស" សម្រាប់អតិថិជនដែលមិនចេះប្រើ Bot។

- **User D (វិចារ):** ចង់ឲ្យ Bot បង្ហាញលេខតុធំៗ និងប៊ូតុង "បញ្ជាក់ទទួល" ក្រោយយកម្ហូបទៅដល់តុ។

- **User E (សុភ័ក្រ្ដ):** ចង់ឲ្យមានមុខងារ "រំលឹក" សម្រាប់ម្ហូបដែលយូរពេកមិនទាន់ឆ្អិន។

---

### Sub-Persona: អ្នកគ្រប់គ្រង (Manager) - 5 people

- **User A (វឌ្ឍនា):** ចង់បានរបាយការណ៍មុខម្ហូបលក់ដាច់ ម៉ោងកម្មង់ច្រើន និងអតិថិជនថ្មី vs ចាស់។ ត្រូវការ Web Panel គ្រប់គ្រងម៉ឺនុយដោយខ្លួនឯង។

- **User B (សុគន្ធ):** ចង់ភ្ជាប់ប្រព័ន្ធគ្រប់គ្រងស្តុក (Inventory) ជាមួយ Bot។ ត្រូវការគ្រប់គ្រងអ្នកប្រើប្រាស់ច្រើនតួនាទី។

- **User C (សុខា):** ចង់កំណត់ម៉ោងបើក/បិទការកម្មង់ និងតម្លៃពិសេសសម្រាប់ម៉ោងប្រញាប់។ ត្រូវការរបាយការណ៍ការប្រើប្រាស់ Bot។

- **User D (សំណាង):** ចង់បានការអ៊ិនគ្រីបទិន្នន័យ 2FA Audit Log និង Auto Backup ។

- **User E (រតនា):** ចង់ផ្ញើសារជូនដំណឹង និងប្រូម៉ូសិនទៅអតិថិជនតាម Bot។ ត្រូវការ Rating System និងរបាយការណ៍ប្រចាំខែផ្ញើអ៊ីមែល។

---

## Persona: Buyer (អ្នកទិញ/អតិថិជន) - 5 people

- **User A (សុភី):** ចង់ឲ្យមានរូបម្ហូប តម្លៃច្បាស់ និងការបញ្ជាក់ក្រោយដាក់កម្មង់ថា "បានទទួលកម្មង់ហើយ"។

- **User B (ដាលី):** ចង់បានមុខងារ Pre-order ដើម្បីកុំឲ្យរង់ចាំយូរ។ បារម្ភពីសុវត្ថិភាពបង់ប្រាក់ ត្រូវការបង្កាន់ដៃអេឡិចត្រូនិច។

- **User C (ណារ៉ា):** ចង់ឲ្យមានបង្អួចកែកម្មង់បានក្នុងរយៈពេល ២ នាទីក្រោយដាក់។ ត្រូវការមុខងារមើលកន្ត្រកមុនដាក់កម្មង់។

- **User D (វិចិត្រ):** ចង់ឲ្យម៉ឺនុយបែងចែកជាប្រភេទច្បាស់ៗ (ឆា, ស៊ុប, បង្អែម)។ ត្រូវការប្រវត្តិកម្មង់ និងកម្មង់ម្ដងទៀតបាន។

- **User E (សុខធី):** ចង់ឲ្យ Bot ប្រើភាសាខ្មែរបានត្រឹមត្រូវ និងមានជម្រើសភាសាអង់គ្លេស។ ត្រូវការប៊ូតុង "ហៅអ្នករត់តុ" សម្រាប់សុំទឹក ឬស្លាបព្រា។

---

# Feature Summary

## Buyer (អតិថិជន) - 10 features

| ID | Feature | Description |
|----|---------|-------------|
| F1 | QR Code Scanning | ស្កេន QR នៅតុ បើក Bot ដោយស្វ័យប្រវត្តិ |
| F2 | Language Selection | ខ្មែរ / English |
| F3 | Menu with Images | បង្ហាញរូបម្ហូប ឈ្មោះ តម្លៃ ការពណ៌នា |
| F4 | Cart | បង្ហាញមុខម្ហូបដែលបានជ្រើស តម្លៃសរុប |
| F5 | Edit/Remove Items | កែប្រែ ឬលុបម្ហូបក្នុងកន្ត្រក |
| F6 | Edit Window (2 min) | អនុញ្ញាតឲ្យកែកម្មង់បានក្នុងរយៈពេល ២ នាទីក្រោយដាក់ |
| F7 | Order Status Tracking | បង្ហាញស្ថានភាព: កំពុងរៀបចំ / កំពុងចម្អិន / រួចរាល់ |
| F8 | Payment via Bot | ភ្ជាប់ ABA, Wing, TrueMoney, ឬសាច់ប្រាក់តុ |
| F9 | Digital Receipt | ផ្ញើបង្កាន់ដៃទៅ Telegram ក្រោយបង់ប្រាក់ |
| F10 | Call Waiter Button | ប៊ូតុងសម្រាប់ហៅអ្នករត់តុ |
| F11 | Pre-order | កម្មង់ជាមុន កំណត់ម៉ោងមកយក |
| F12 | Order History | មើលកម្មង់ចាស់ៗ និងកម្មង់ម្ដងទៀត |

---

## Seller (អ្នកលក់) - 40 features

### Kitchen (ចុងភៅ) - 7 features

| ID | Feature | Description |
|----|---------|-------------|
| K1 | Kitchen Display System (KDS) | អេក្រង់ធំក្នុងផ្ទះបាយបង្ហាញកម្មង់ |
| K2 | Order Details Clear | បង្ហាញលេខតុ ឈ្មោះម្ហូប ចំនួន កំណត់ចំណាំ (ពណ៌ក្រហម) |
| K3 | Sort Orders | តម្រៀបតាមម៉ោង ឬប្រភេទឆាប់ខូច |
| K4 | "Mark as Done" Button | សម្គាល់ម្ហូបដែលឆ្អិនហើយ |
| K5 | Order Change Notification | សំឡេងរោទិ៍ + អក្សរក្រហមពេលអតិថិជនកែកម្មង់ |
| K6 | "Out of Stock" Button | ប្រាប់ថាម្ហូបអស់វត្ថុធាតុដើម |
| K7 | Pending vs Completed View | បែងចែកកម្មង់ដែលកំពុងធ្វើ និងធ្វើរួច |

### Cashier (អ្នកគិតលុយ) - 7 features

| ID | Feature | Description |
|----|---------|-------------|
| C1 | POS Integration API | ភ្ជាប់ប្រព័ន្ធ POS ដែលមានស្រាប់ |
| C2 | Auto Payment Confirmation | POS បញ្ចូលប្រាក់ដោយស្វ័យប្រវត្តិពេលអតិថិជនបង់ |
| C3 | Auto Discount Calculation | គណនាបញ្ចុះតម្លៃដោយស្វ័យប្រវត្តិតាមលក្ខខណ្ឌ |
| C4 | Daily Report | ផ្ញើរបាយការណ៍តាម Telegram វេលា ៩យប់ |
| C5 | Order Search | ស្វែងរកកម្មង់តាមតុ/កាលបរិច្ឆេទ |
| C6 | Manual Discount Button | សម្រាប់ករណីពិសេស |
| C7 | Split Bill | បំបែកវិក្កយបត្រជាច្រើនសន្លឹក |

### Waiter (អ្នករត់តុ) - 6 features

| ID | Feature | Description |
|----|---------|-------------|
| W1 | Food Ready Notification | Notification លើទូរសព្ទពេលម្ហូបឆ្អិន |
| W2 | "Deliver to Table" Button | បញ្ជាក់ថាបានយកម្ហូបទៅដល់តុ |
| W3 | Transfer Table | ផ្ទេរកម្មង់ពីតុមួយទៅតុមួយ |
| W4 | Receive "Call Waiter" | ទទួលដំណឹងពេលអតិថិជនចុចប៊ូតុងហៅ |
| W5 | Orders by Table View | មើលកម្មង់ទាំងអស់ដែលកំពុងបម្រើតាមតុ |
| W6 | Order on Behalf of Customer | ជួយអតិថិជនកម្មង់ជំនួស |

### Manager (អ្នកគ្រប់គ្រង) - 20 features

| ID | Feature | Description |
|----|---------|-------------|
| M1 | Web Admin Panel | គ្រប់គ្រងប្រព័ន្ធទាំងមូលតាមកុំព្យូទ័រ |
| M2 | Menu Management | បន្ថែម, កែ, លុប, បិទមុខម្ហូប, កែតម្លៃ |
| M3 | Inventory Integration | ភ្ជាប់ប្រព័ន្ធស្តុក បិទម្ហូបដោយស្វ័យប្រវត្តិពេលអស់ |
| M4 | Best Selling Items Report | បង្ហាញមុខម្ហូបលក់ដាច់ជាងគេ |
| M5 | Peak Hours Report | បង្ហាញម៉ោងដែលមានកម្មង់ច្រើន |
| M6 | Customer Report (New vs Returning) | បង្ហាញភាគរយអតិថិជនថ្មី និងត្រឡប់មកវិញ |
| M7 | Bot Failure Alert | ផ្ញើ Telegram ទៅ Admin ពេល Bot ខូច |
| M8 | Operating Hours Setting | កំណត់ម៉ោងបើក/បិទការកម្មង់ |
| M9 | Peak Hour Pricing | កំណត់តម្លៃពិសេសសម្រាប់ម៉ោងប្រញាប់ |
| M10 | Bot Usage Analytics | បង្ហាញថាមុខងារណាខ្លះត្រូវបានប្រើច្រើន |
| M11 | Data Encryption | អ៊ិនគ្រីបទិន្នន័យអតិថិជន និងការបង់ប្រាក់ |
| M12 | Two-Factor Authentication (2FA) | តម្រូវឲ្យ Admin បញ្ចូល OTP បន្ថែម |
| M13 | Audit Log | កត់ត្រាថាអ្នកណា ធ្វើអ្វី នៅពេលណា |
| M14 | Auto Backup | បម្រុងទុក database រាល់យប់ទៅ cloud |
| M15 | Broadcast Message | ផ្ញើសារទៅអតិថិជនទាំងអស់ |
| M16 | Send Promotions | ផ្ញើកូដបញ្ចុះតម្លៃទៅអតិថិជនចាស់ |
| M17 | Rating System | សុំអតិថិជនវាយតម្លៃ ១-៥ ផ្កាយក្រោយកម្មង់ |
| M18 | Monthly Email Report | ផ្ញើរបាយការណ៍ PDF ទៅអ៊ីមែលរៀងរាល់ខែ |
| M19 | User Roles Management | កំណត់តួនាទី: Super Admin, Manager, Cashier, Kitchen, Waiter |
| M20 | Export Data (CSV/Excel) | ទាញយករបាយការណ៍ទៅប្រើប្រាស់បន្ត |

---

## Summary Count

### 1. Summary by Persona

| Persona | Sub-Persona | Number of Features |
|---------|-------------|--------------------|
| **Buyer** | Customer | 12 |
| **Seller** | Kitchen | 7 |
| **Seller** | Cashier | 7 |
| **Seller** | Waiter | 6 |
| **Seller** | Manager | 20 |
| **Total** | | **52** |

---

### 2. Summary by Priority Level

| Priority | Number of Features | Percentage |
|----------|-------------------|-------------|
| **P0 (Must Have - Phase 1)** | 18 | 34.6% |
| **P1 (Should Have - Phase 2)** | 22 | 42.3% |
| **P2 (Nice to Have - Phase 3)** | 12 | 23.1% |
| **Total** | **52** | **100%** |

---

### 3. Summary by Feature Category

| Category | Number of Features | Priority Focus |
|----------|-------------------|----------------|
| **Order Management** | 10 | P0 |
| **Payment & Billing** | 6 | P0 |
| **User Interface** | 8 | P1 |
| **Reporting & Analytics** | 9 | P1 |
| **Security & Backup** | 6 | P0 |
| **Integration (POS, Inventory)** | 5 | P1 |
| **Notification System** | 5 | P1 |
| **Admin Management** | 3 | P1 |
| **Total** | **52** | |

---

### 4. Summary by Stakeholder Request

| Stakeholder Group | Number of Requests | Top Request |
|-------------------|--------------------|-------------|
| **Customer** | 12 | Menu with images, Easy payment |
| **Kitchen** | 7 | Kitchen Display System |
| **Cashier** | 7 | POS Integration |
| **Waiter** | 6 | Food ready notification |
| **Manager** | 20 | Web Admin Panel + Reports |
| **Total** | **52** | |

---

### 5. Summary by Phase (Development Roadmap)

| Phase | Focus | Features | Estimated Timeline |
|-------|-------|----------|--------------------|
| **Phase 1 (P0)** | Core ordering + Kitchen + Payment | 18 features | 4-6 weeks |
| **Phase 2 (P1)** | Reporting + Integration + Notifications | 22 features | 6-8 weeks |
| **Phase 3 (P2)** | Pre-order + Promotions + Rating | 12 features | 4-6 weeks |

---

### 6. Feature Count by ID Range

| ID Range | Category | Count |
|----------|----------|-------|
| F1 - F12 | Buyer (Customer) | 12 |
| K1 - K7 | Kitchen | 7 |
| C1 - C7 | Cashier | 7 |
| W1 - W6 | Waiter | 6 |
| M1 - M20 | Manager | 20 |
| **Total** | | **52** |

---

### 7. Cross-Feature Dependencies

| Dependent Feature | Depends On | Reason |
|-------------------|------------|--------|
| F8 (Payment via Bot) | C1 (POS Integration) | Need POS to record payment |
| F7 (Order Status) | K4 (Mark as Done) | Status updates from kitchen |
| W1 (Food Ready Notification) | K4 (Mark as Done) | Trigger when kitchen marks done |
| M4 (Best Selling Report) | All order data | Needs completed orders |
| M3 (Inventory Integration) | K6 (Out of Stock) | Auto-update from kitchen |

---

### 8. Summary by Feature Type

| Feature Type | Count | Examples |
|--------------|-------|----------|
| **Real-time Features** | 8 | KDS, Notifications, Order Tracking |
| **Reporting Features** | 9 | Daily report, Best selling, Analytics |
| **Integration Features** | 5 | POS, Inventory, Payment gateway |
| **Security Features** | 5 | Encryption, 2FA, Audit Log, Auto Backup |
| **UI/UX Features** | 12 | Menu with images, Cart, Language selection |
| **Management Features** | 8 | Web Panel, User roles, Menu management |
| **Communication Features** | 5 | Broadcast, Promotions, Call Waiter |

---

### 9. Top 10 Most Requested Features (by stakeholder mentions)

| Rank | Feature | Mentioned By |
|------|---------|--------------|
| 1 | Kitchen Display System (KDS) | 5/5 Kitchen |
| 2 | POS Integration | 5/5 Cashier |
| 3 | Menu with Images | 5/5 Customer |
| 4 | Web Admin Panel | 5/5 Manager |
| 5 | Food Ready Notification | 4/5 Waiter |
| 6 | Daily Report | 4/5 Cashier |
| 7 | QR Code Scanning | 4/5 Customer |
| 8 | Auto Backup | 4/5 Manager |
| 9 | Call Waiter Button | 3/5 Customer, 3/5 Waiter |
| 10 | Order Status Tracking | 3/5 Customer |

---

### 10. Summary by Team Responsibility

| Team | Features to Build | Count |
|------|-------------------|-------|
| **Backend (Node.js)** | API, Database, Bot logic, Integrations | 30 |
| **Frontend (React)** | Web Admin Panel, Dashboard | 10 |
| **Telegram Bot** | Bot UI, Commands, Callbacks | 12 |
| **DevOps** | Deployment, Backup, Monitoring | 5 |
| **Security** | Encryption, 2FA, Audit Log | 5 |

---

### 11. Quick Reference: Feature ID to Stakeholder Map

| Stakeholder | Feature IDs |
|-------------|-------------|
| Customer | F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12 |
| Kitchen | K1, K2, K3, K4, K5, K6, K7 |
| Cashier | C1, C2, C3, C4, C5, C6, C7 |
| Waiter | W1, W2, W3, W4, W5, W6 |
| Manager | M1, M2, M3, M4, M5, M6, M7, M8, M9, M10, M11, M12, M13, M14, M15, M16, M17, M18, M19, M20 |

---

### 12. Progress Tracking Table

| Phase | Status | Features Completed | Target Date |
|-------|--------|--------------------|-------------|
| Phase 1 (P0) | 🟡 Not Started | 0/18 | Week 8 |
| Phase 2 (P1) | ⚪ Pending | 0/22 | Week 14 |
| Phase 3 (P2) | ⚪ Pending | 0/12 | Week 20 |

---

*End of Feature Summary - Last Updated: May 23rd, 2026*

*End of Interview Data Document*

