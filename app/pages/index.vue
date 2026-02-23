<template>
  <div>
    <div class="page-header">
      <h1>Dashboard</h1>
      <button class="ghost">Print</button>
    </div>

    <div class="dashboard-grid">
      <!-- Banner (left) -->
      <section class="card banner">
        <div class="banner-text">
          <h2>Welcome to PayPen</h2>
          <p>The best place for pension scheme management.</p>
          <button class="primary">Learn More</button>
        </div>

        <div class="banner-art" aria-hidden="true">
          <div class="head"></div>
          <div class="body"></div>
        </div>
      </section>

      <!-- Balance (right) -->
      <section class="card balance">
        <div class="card-head">
          <h3>Account Balance</h3>
        </div>

        <div class="balance-list">
          <div class="balance-item">
            <div class="badge">$</div>
            <div class="meta">
              <div class="label">Dollar</div>
              <div class="value">$ 20,000.00</div>
            </div>
          </div>

          <div class="balance-item">
            <div class="badge">€</div>
            <div class="meta">
              <div class="label">Euro</div>
              <div class="value">€ 20,000.00</div>
            </div>
          </div>

          <div class="balance-item">
            <div class="badge">£</div>
            <div class="meta">
              <div class="label">Pound</div>
              <div class="value">£ 20,000.00</div>
            </div>
          </div>
        </div>
      </section>

      <!-- User Profile (left) -->
      <section class="card">
        <div class="card-head">
          <h3>User Profile</h3>
        </div>

        <div class="profile">
          <div class="avatar-big"></div>

          <div class="fields">
            <div class="row">
              <span class="k">Name</span>
              <span class="v">Abby Cooper</span>
            </div>
            <div class="row">
              <span class="k">Date of Joining</span>
              <span class="v">July 25, 2016</span>
            </div>
            <div class="row">
              <span class="k">Material Status</span>
              <span class="v">Married</span>
            </div>
            <div class="row">
              <span class="k">Address</span>
              <span class="v">7529 E Pecan St, Portland Illinois 29125, United States</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Beneficiaries (right) -->
      <section class="card">
        <div class="card-head">
          <h3>Beneficiaries</h3>
        </div>

        <div class="benef-grid">
          <div class="benef-card">
            <div class="avatar-sm"></div>
            <div class="benef-fields">
              <div class="brow"><span class="k">Name</span><span class="v">Arlene Fox</span></div>
              <div class="brow"><span class="k">Relation</span><span class="v">Son</span></div>
              <div class="brow"><span class="k">Percentage</span><span class="v">50%</span></div>
            </div>
          </div>

          <div class="benef-card">
            <div class="avatar-sm"></div>
            <div class="benef-fields">
              <div class="brow"><span class="k">Name</span><span class="v">Natasha Fox</span></div>
              <div class="brow"><span class="k">Relation</span><span class="v">Daughter</span></div>
              <div class="brow"><span class="k">Percentage</span><span class="v">50%</span></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contribution (left) -->
      <section class="card">
        <div class="card-head split">
          <h3>Contribution History</h3>
          <button class="link">See all</button>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th>Date</th>
                <th>Employee</th>
                <th>Employer</th>
                <th class="right">Amount</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>1</td>
                <td>Aug 28, 2019</td>
                <td>Theresa Webb</td>
                <td>PayPen</td>
                <td class="right">$500</td>
              </tr>
              <tr>
                <td>2</td>
                <td>May 07, 2019</td>
                <td>Arlene McCoy</td>
                <td>PayPen</td>
                <td class="right">$640</td>
              </tr>
              <tr>
                <td>3</td>
                <td>Mar 23, 2019</td>
                <td>Robert Fox</td>
                <td>PayPen</td>
                <td class="right">$440</td>
              </tr>
              <tr>
                <td>4</td>
                <td>Feb 08, 2019</td>
                <td>Esther Howard</td>
                <td>PayPen</td>
                <td class="right">$700</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- Documents (right) -->
      <section class="card">
        <div class="card-head split">
          <h3>Documents</h3>
          <button class="ghost small">+ Upload</button>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th>Title</th>
                <th>Date</th>
                <th>Type</th>
                <th class="right">Download</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>1</td>
                <td>Passport Scan</td>
                <td>21.07.2018</td>
                <td>PDF</td>
                <td class="right"><button class="icon">⬇️</button></td>
              </tr>
              <tr>
                <td>2</td>
                <td>Photo</td>
                <td>01.09.2018</td>
                <td>PNG</td>
                <td class="right"><button class="icon">⬇️</button></td>
              </tr>
              <tr>
                <td>3</td>
                <td>Insurance Doc</td>
                <td>13.01.2019</td>
                <td>PDF</td>
                <td class="right"><button class="icon">⬇️</button></td>
              </tr>
              <tr>
                <td>4</td>
                <td>ID Card</td>
                <td>03.03.2019</td>
                <td>PDF</td>
                <td class="right"><button class="icon">⬇️</button></td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
/* Header */
.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 6px 0 12px;
}
.page-header h1 {
  margin: 0;
  font-size: 16px;
  color: #101828;
}

/* ✅ One grid like reference */
.dashboard-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 14px;
  align-items: start;
}

/* Cards */
.card {
  background: #fff;
  border: 1px solid #eaecf0;
  border-radius: 12px;
  box-shadow: 0 10px 22px rgba(16, 24, 40, 0.06);
  padding: 16px;
  min-width: 0;
}

.card-head {
  margin-bottom: 12px;
}
.card-head.split {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}
.card-head h3 {
  margin: 0;
  font-size: 13px;
  color: #101828;
}

/* Banner */
.banner {
  background: linear-gradient(135deg, #1f2430, #2c3142);
  color: #fff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  padding: 18px;
  min-height: 140px;
}
.banner h2 {
  margin: 0 0 6px;
  font-size: 18px;
}
.banner p {
  margin: 0 0 12px;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.75);
}
.banner-art {
  width: 140px;
  height: 90px;
  position: relative;
  opacity: 0.85;
}
.banner-art .head {
  position: absolute;
  right: 12px;
  top: 6px;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.12);
  border: 2px solid rgba(255, 255, 255, 0.25);
}
.banner-art .body {
  position: absolute;
  right: 10px;
  top: 52px;
  width: 54px;
  height: 34px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.12);
  border: 2px solid rgba(255, 255, 255, 0.18);
}

/* Balance */
.balance-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.balance-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px;
  border: 1px solid #eaecf0;
  border-radius: 12px;
}
.badge {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  background: #f2f4f7;
  font-weight: 900;
}
.meta .label {
  font-size: 12px;
  color: #667085;
}
.meta .value {
  font-size: 13px;
  font-weight: 900;
  color: #101828;
}

/* Profile */
.profile {
  display: grid;
  grid-template-columns: 68px 1fr;
  gap: 12px;
}
.avatar-big {
  width: 68px;
  height: 68px;
  border-radius: 18px;
  border: 1px solid #eaecf0;
  background: linear-gradient(135deg, #e5e7eb, #f3f4f6);
}
.fields {
  display: grid;
  gap: 8px;
}
.row {
  display: grid;
  grid-template-columns: 140px 1fr;
  gap: 10px;
}

/* Beneficiaries */
.benef-grid {
  display: grid;
  gap: 10px;
}
.benef-card {
  display: grid;
  grid-template-columns: 44px 1fr;
  gap: 12px;
  padding: 12px;
  border: 1px solid #eaecf0;
  border-radius: 12px;
}
.avatar-sm {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  border: 1px solid #eaecf0;
  background: linear-gradient(135deg, #e5e7eb, #f3f4f6);
}
.benef-fields {
  display: grid;
  gap: 6px;
}
.brow {
  display: grid;
  grid-template-columns: 90px 1fr;
  gap: 10px;
}

/* Tables */
.table-wrap {
  overflow: auto;
}
table {
  width: 100%;
  border-collapse: collapse;
  font-size: 12px;
}
thead th {
  text-align: left;
  color: #667085;
  font-weight: 800;
  border-bottom: 1px solid #eaecf0;
  padding: 10px 8px;
  white-space: nowrap;
}
tbody td {
  border-bottom: 1px solid #eaecf0;
  padding: 10px 8px;
  white-space: nowrap;
}
tbody tr:hover {
  background: #f9fafb;
}
.right {
  text-align: right;
}

/* Typography */
.k {
  font-size: 12px;
  color: #667085;
}
.v {
  font-size: 12px;
  font-weight: 800;
  color: #101828;
}

/* Buttons */
.primary {
  border: none;
  background: #fff;
  color: #111827;
  border-radius: 10px;
  padding: 10px 12px;
  font-weight: 900;
  cursor: pointer;
}
.ghost {
  border: 1px solid #eaecf0;
  background: #fff;
  border-radius: 10px;
  padding: 10px 12px;
  font-weight: 800;
  cursor: pointer;
}
.ghost.small {
  padding: 8px 10px;
  font-size: 12px;
}
.link {
  border: none;
  background: transparent;
  color: #1d4ed8;
  font-weight: 900;
  cursor: pointer;
}
.icon {
  width: 36px;
  height: 36px;
  border-radius: 12px;
  border: 1px solid #eaecf0;
  background: #fff;
  cursor: pointer;
}

@media (max-width: 980px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
  }
  .row,
  .brow {
    grid-template-columns: 1fr;
  }
}
</style>