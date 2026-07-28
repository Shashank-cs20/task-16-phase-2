1. Schema

-- migrations/010_tenants.sql
CREATE TABLE tenants (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug       TEXT NOT NULL UNIQUE,
  name       TEXT NOT NULL,
  status     TEXT NOT NULL DEFAULT 'active',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

ALTER TABLE users       ADD COLUMN tenant_id UUID NOT NULL REFERENCES tenants(id);
ALTER TABLE documents   ADD COLUMN tenant_id UUID NOT NULL REFERENCES tenants(id);
ALTER TABLE orders      ADD COLUMN tenant_id UUID NOT NULL REFERENCES tenants(id);
ALTER TABLE jobs        ADD COLUMN tenant_id UUID NOT NULL REFERENCES tenants(id);

CREATE INDEX idx_users_tenant      ON users(tenant_id);
CREATE INDEX idx_documents_tenant  ON documents(tenant_id);
CREATE INDEX idx_orders_tenant     ON orders(tenant_id);
CREATE INDEX idx_jobs_tenant       ON jobs(tenant_id);

CREATE POLICY tenant_isolation ON documents
  USING (tenant_id = current_setting('app.tenant_id')::uuid);

CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::uuid);

CREATE POLICY tenant_isolation ON jobs
  USING (tenant_id = current_setting('app.tenant_id')::uuid);

2. Tenant middleware

// src/middleware/tenant.js
const resolveTenant = async (req, res, next) => {
  const host = req.hostname;
  const slug = host.split('.')[0];

  const { rows } = await db.query(
    'SELECT * FROM tenants WHERE slug=$1 AND status=$2',
    [slug, 'active']
  );

  if (!rows.length) return res.status(404).json({ error: 'Tenant not found' });

  req.tenant = rows[0];
  await db.query(SET LOCAL app.tenant_id='${rows[0].id}');
  next();
};

module.exports = { resolveTenant };

ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders    ENABLE ROW LEVEL SECURITY;
ALTER TABLE jobs      ENABLE ROW LEVEL SECURITY;
// src/app.js
const { resolveTenant } = require('./middleware/tenant');
app.use(resolveTenant);

3. Tenant-scoped queries

 src/db.js
const { Pool } = require('pg');
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

const tenantQuery = async (tenantId, text, params) => {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query(SET LOCAL app.tenant_id='${tenantId}');
    const result = await client.query(text, params);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
};

module.exports = { pool, tenantQuery };

4. S3 isolation

 src/documents.js
const getTenantPrefix = (tenantId) => tenants/${tenantId}/;

const getDownloadUrl = async (req, res) => {
  const { tenant, user } = req;
  const { id }           = req.params;

  const { rows } = await tenantQuery(
    tenant.id,
    'SELECT * FROM documents WHERE id=$1 AND tenant_id=$2',
    [id, tenant.id]
  );

  if (!rows.length) return res.status(404).json({ error: 'Not found' });

  if (!rows[0].s3_key.startsWith(getTenantPrefix(tenant.id))) {
    return res.status(403).json({ error: 'Forbidden' });
  }

  const url = await getSignedUrl(s3, new GetObjectCommand({
    Bucket: BUCKET,
    Key:    rows[0].s3_key
  }), { expiresIn: 900 });

  res.json({ download_url: url });
};

5. Tenant limits

-- migrations/011_tenant_limits.sql
CREATE TABLE tenant_limits (
  tenant_id      UUID PRIMARY KEY REFERENCES tenants(id),
  max_documents  INTEGER NOT NULL DEFAULT 1000,
  max_storage_mb INTEGER NOT NULL DEFAULT 5000,
  max_users      INTEGER NOT NULL DEFAULT 50,
  max_jobs       INTEGER NOT NULL DEFAULT 500
);

CREATE TABLE tenant_usage (
  tenant_id      UUID PRIMARY KEY REFERENCES tenants(id),
  documents      INTEGER NOT NULL DEFAULT 0,
  storage_mb     INTEGER NOT NULL DEFAULT 0,
  users          INTEGER NOT NULL DEFAULT 0,
  jobs           INTEGER NOT NULL DEFAULT 0,
  updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

Expected output:
acme upload     presigned URL under tenants/<acme-id>/
cross-tenant    404 Not found
rls acme        only acme docs visible
rls globex      only globex docs visible
s3              tenants/<acme-id>/ and tenants/<globex-id>/ separate
limits          usage < max for each tenant
alerts          CrossTenantAccessAttempt fires on attempt

<img width="1536" height="1024" alt="ss2601" src="https://github.com/user-attachments/assets/7ffe727a-f3f8-4c4d-9bbb-78edc7e67f7e" />
