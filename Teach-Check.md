### 1. Repository Structure Verification

**Goal:** Show the Instructor that your code contains a clean, working separation of concerns matching our architectural rules.

**Requirements:**
- `/src/handlers` files must remain strictly focused on chat messages.
- All core calculations or network integration code must live inside `/src/services`.

### 2. Live Third-Party Mockup Integration

**Goal:** Demonstrate your bot executing an asynchronous connection out to a web API endpoint during a live session.

**Requirements:**
- The bot must fetch dynamic data such as currency conversion rates, weather telemetry, or external mock payment state arrays.
- Process the data cleanly in real time.

### 3. Exception Verification

**Goal:** Show that your backend handles network connectivity drops gracefully.

**What the Instructor will do:**
- Input an invalid validation parameter, OR simulate a failed server reply.

**Expected behavior:**
- The bot notifies the user of the error without crashing the master server process.

### 4. Agile Progress Verification

**Goal:** Your GitHub Project Board must demonstrate active card management tracking tasks across Sprint 4 columns.

**Requirements:**
- All core integration tasks must link directly back to verified developer assignments.

---

## Summary Checklist

| # | Deliverable | Status |
|---|-------------|--------|
| 1 | Repository Structure (handlers vs services) | |
| 2 | Live API Integration | |
| 3 | Exception Handling (no crash) | |
| 4 | Agile Board (Sprint 4 columns) | |