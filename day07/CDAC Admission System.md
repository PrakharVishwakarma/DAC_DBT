## CDAC Admission System — Self Learning

1. **Conceptual/Logical Model Draft**
   - **ccat_result** *(formno, name, ab_rank, abc_rank, ...)*
   - **centers** *(centerid, cname, caddress, ...)*
   - **courses** *(courseid, courname, cfees, ...)*
   - **center_courses** *(offer_id, centerid, courseid, capacity, ...)*
   - **preferences** *(formno, centerid, courseid, pref_no, freeze, ...)*
   - **allocations** *(candidate_id, offer_id, status, ...)*
      - **offer_id** represents **course_id & center_id combination**.

2. **For evaluation — Table design with Sample Data + Round1 Alloc SP + Round2 Alloc SP.**
   * Round1 Alloc SP using Cursor.
   * Round2 Alloc SP using Cursor.

3. **Hint1:** Basic table structure is given above. You may consider sample transaction data to see if further normalized structure can be formed.

4. **Hint2:** Sample Data for Testing -- **max 3 centers** with **max 3 courses** with **max 3 seats**.

5. **Hint3:** Generate required sample **students data** *(num_studs > total seats)*.
   * Each student may have **1 or 2 preferences**.
