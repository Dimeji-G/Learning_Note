## MongoDB Introduction
MongoDB first came out in 2009

One of MongoDB selling point is allowing users to scale their databases both vertically and horizontally

Plus MongoDB is OpenSource

As of 2022, MongoDB Latest version is 5.0

MongoDB has implemented:
1. Schema Validation
2. ACID Compliance
3. Joins

It has also added unique prepositions like:
1. Sharding: Allowing database to scale horizontally, allows for data locality while also giving you the option to reshard on demand (Industry-Leading)
2. Client-Side Field-Level Encryption: Allows you to encrypt sensitive data before it even leaves the client, meaning it's never unencrypted when its in the database

### How to Install MongoDB, locally or on the cloud
regardless of the option you choose, you'll need to all three, MongoDB, MongoDB shell, and MongoDB tools 

**Installing locally comes with major responsibilites like:**
<img src=./Images/Self-Managed-Responsibilites.png>

**Installing in the cloud has various options**: there are multiple service providers that offer MongoDB as a service, It's Important you take note of the connection strings
<img src=./Images/Hosted_Solutions.png>

### MongoDB Different Versions
There are two different versions:
1. MongoDB Community
2. MongoDB Enterprise

Core features are the same but MongoDB offers advanced security options, additional storage engines, management tools, MongoDB Enterprise Operator for Kubernetes and the MongoDB Connector for BI

### Installing on Windows and MAC (Read the documentation)
**To install on Linux:**
You're going to need node package manager

## What is a Replica Set?

A **replica set** is multiple MongoDB instances (mongod processes) working together to maintain the same data set.

---

### Key Components

#### Roles:
- **Primary**: One member elected to receive all write operations
- **Secondaries**: Remaining members that replicate data from the primary asynchronously

---

### Key Benefits

1. **Redundancy**: Data is replicated across multiple locations
2. **High Availability**: Database continues working even if one or more instances fail

---

### How Failover Works

If the primary becomes unavailable:
1. Remaining secondaries call for an election
2. A new primary is elected from the secondaries
3. Database operations continue

---

### Best Practices

#### Minimum 3 Members Required
- **Why?** Elections require **more than half** of members to vote successfully
- With only 2 members: If one fails, the remaining member can't get majority vote (needs 2 out of 2)
- With 3 members: If one fails, remaining 2 can elect a new primary (2 out of 3 = majority ✓)

#### Odd Number Preferred
- Makes elections more likely to succeed
- Recommended: 3, 5, or 7 voting members

#### Additional Notes:
- Maximum of **7 voting members** per replica set
- You can configure members to be non-voting or unable to become primary

**DO NOT USE SINGLE MONGOD IN PRODUCTION**
  - Only one process = single point of failure
  - If process fails → entire database is down
  - If hard drive fails → data may be completely lost

Use **replica sets** (minimum 3 members) for production environments

## What is Mongod?

**Mongod** is the core daemon process of MongoDB. It's the main server process that runs MongoDB.


### What Mongod Does:
- Handles data requests from MongoDB shell or drivers
- Manages data access
- Performs background management operations


### Running Mongod Locally

#### Basic Setup:
```bash
# Create folders
mkdir MongoDB-essentials
cd MongoDB-essentials
mkdir mongod-only

# Start mongod with custom data directory
mongod --dbpath mongod-only
```

#### Default Settings:
- **Port**: 27017
- **Default data directory**: `/data/db` (read-only on modern macOS - must specify custom path)

---

### Connecting with MongoDB Shell

```bash
# Open second terminal and run:
mongosh

# This auto-connects to localhost:27017
```

#### Basic Commands:
```bash
show databases
db.test.insertOne({hello: "world"})
```

---

## Set up a Replica Set from the Command Line

This method is useful for learning/testing. **For production, use configuration files instead.**

---

### Step 1: Prepare Environment

```bash
# Terminate any running mongod process
# Press Ctrl + C in mongod terminal

# Exit mongosh if running
# Press Ctrl + D

# Create and navigate to folder
mkdir replica-set-cmdline
cd replica-set-cmdline
```

---

### Step 2: Create Key File for Authentication

```bash
# Generate key file
openssl rand -base64 755 > keyfile

# Lock down permissions (only current user can read)
chmod 400 keyfile
```

**Note:** 
- Key file provides minimum security between replica set members
- For production: Use X.509 certificates instead

---

### Step 3: Create Directory Structure

```bash
# Create folders for 3 mongod processes (m1, m2, m3)
mkdir -p m{1,2,3}/db

# Verify folders created
ls
```

This uses **shell parameter expansion** to create: `m1/db`, `m2/db`, `m3/db`

---

### Step 4: Start Three Mongod Processes

#### First Instance (Port 27017):
```bash
mongod --replSet myReplSet --dbpath m1/db --logpath m1/mongod.log --port 27017 --fork --keyFile keyfile
```

#### Second Instance (Port 27018):
```bash
mongod --replSet myReplSet --dbpath m2/db --logpath m2/mongod.log --port 27018 --fork --keyFile keyfile
```

#### Third Instance (Port 27019):
```bash
mongod --replSet myReplSet --dbpath m3/db --logpath m3/mongod.log --port 27019 --fork --keyFile keyfile
```

**Command Breakdown:**
- `--replSet myReplSet`: Names the replica set
- `--dbpath`: Where data files are stored
- `--logpath`: Where log files are written
- `--port`: Port number for this instance
- `--fork`: Runs process in background
- `--keyFile`: Enables authentication between members

---

### Step 5: Connect and Initiate Replica Set

```bash
# Connect to first instance
mongosh

# Initiate replica set
rs.initiate()
```

---

### Step 6: Create First Admin User

```bash
# Switch to admin database
use admin

# Create root user (uses localhost exception for first user)
db.createUser({
  user: "yourname",
  pwd: passwordPrompt(),
  roles: ["root"]
})
```

**Localhost Exception:** Allows creating the first user before authentication is fully enforced. After this, you must authenticate to create more users. Ensure the user has enough priviledges, e.g root

---

### Step 7: Authenticate

```bash
db.getSiblingDB("admin").auth("yourname", passwordPrompt())
```

---

### Step 8: Add Other Replica Set Members

```bash
# Add second member
rs.add("localhost:27018")

# Add third member
rs.add("localhost:27019")
```

**Tip:** Press `Up` arrow to recall previous commands and edit them

---

### Step 9: Verify Replica Set Status

```bash
# Full status
rs.status()

# Compact replication info
db.serverStatus().repl
```

Look for:
- All 3 members present (ports 27017, 27018, 27019)
- One primary and two secondaries

---

### Cleanup (When Done)

```bash
# Exit mongosh
exit  # or Ctrl + D

# Shut down all mongod processes
killall mongod

# Remove everything
cd ..
rm -rf replica-set-cmdline
```

---

### Important Notes

- Good for: Learning, testing, development
- Not for production: Use config files instead (covered in next section)
- Use X.509 certificates in production (not just key files)

---

## Set Up a Replica Set with Config Files

**Recommended method for production deployments** - easier to manage and can be version-controlled.

---

### Step 1: Create Folder Structure

```bash
mkdir replicaset
cd replicaset

# Create keyfile and secure it
openssl rand -base64 755 > keyfile
chmod 400 keyfile

# Create folders for 3 members using shell parameter expansion
mkdir -p m{1,2,3}/db

# Create empty config file
touch m1.conf
```

---

### Step 2: Create Configuration File (m1.conf)

```yaml
storage:
  dbPath: m1/db

net:
  bindIp: localhost
  port: 27017

security:
  authorization: enabled
  keyFile: keyfile

systemLog:
  destination: file
  path: m1/mongod.log

processManagement:
  fork: true

replication:
  replSetName: mongodb-essentials-rs
```

---

### Step 3: Create Config Files for Other Members

```bash
# Copy config file to m2 and m3
cp m1.conf m2.conf
cp m1.conf m3.conf
```

**Edit m2.conf:**
- Change `dbPath: m2/db`
- Change `port: 27018`
- Change `path: m2/mongod.log`

**Edit m3.conf:**
- Change `dbPath: m3/db`
- Change `port: 27019`
- Change `path: m3/mongod.log`

---

### Step 4: Start Mongod Processes

```bash
mongod -f m1.conf
mongod -f m2.conf
mongod -f m3.conf
```

---

### Step 5: Connect and Configure Replica Set

```bash
# Connect to first instance
mongosh

# Switch to admin database
use admin

# Create config variable
config = {
  _id: "mongodb-essentials-rs",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
}

# Initiate replica set with config
rs.initiate(config)
```

---

### Step 6: Create First Admin User

```bash
db.createUser({
  user: "naomi",
  pwd: passwordPrompt(),
  roles: ["root"]
})
```

**Note:** Uses **localhost exception** to create first user before full authentication is enforced.

---

### Step 7: Authenticate

```bash
db.getSiblingDB("admin").auth("naomi", passwordPrompt())
```

---

### Step 8: Verify Replica Set

```bash
# Full status with health information
rs.status()

# Compact host list
db.serverStatus().repl
```

Look for:
- 1 primary
- 2 secondaries

**Note:** The primary might not be localhost:27017. When `rs.initiate(config)` runs, all three members participate in an election. The primary is determined by factors like which member was ready first, not by the `_id` order. MongoDB's automatic election ensures the best candidate becomes primary.

---

### Understanding Primary Election

When you run `rs.initiate(config)`, all members start an election to choose a primary. The election considers:

1. **Which member was ready first** - The member ready to participate first has an advantage
2. **Priority** - All members have default priority of 1 (equal)
3. **Data freshness** - Member with most up-to-date data preferred
4. **Network latency** - Communication speed between members

**Is it a problem if 27017 isn't the primary?** No, this is completely normal and fine! Any member can become primary. If the current primary fails, another member automatically becomes the new primary.

**Want to control which member becomes primary?** You can set priority values in the config. Higher priority members are more likely to become primary:

```javascript
config = {
  _id: "mongodb-essentials-rs",
  members: [
    { _id: 0, host: "localhost:27017", priority: 2 },  // Higher priority = more likely primary
    { _id: 1, host: "localhost:27018", priority: 1 },
    { _id: 2, host: "localhost:27019", priority: 1 }
  ]
}
```

For learning and testing, it doesn't matter which member is primary - the replica set functions the same way regardless!

---

### Restarting After System Reboot

If you restart your machine or come back later, you don't need to reconfigure everything:

```bash
cd replicaset
mongod -f m1.conf
mongod -f m2.conf
mongod -f m3.conf
```

Your replica set will be ready to use again!

---

### Key Advantages of Config Files

Easier to use and manage  
Can be checked into version control  
Recommended for production deployments  
No need to remember complex command-line arguments

---

## Import the Sample Data

MongoDB Database Tools include utilities for data management:
- **mongostat**: Get statistics on running mongod
- **mongodump**: Export collections to BSON dump files
- **mongorestore**: Import BSON dump files
- **mongoexport**: Export collection data to JSON or BSON
- **mongoimport**: Import collection data from JSON or CSV files ✓ (used in this section)

---

### Step 1: Download Sample Datasets

Download datasets from the course GitHub repo to your `MongoDB-essentials` folder.

---

### Step 2: Import Data Using mongoimport

#### Command Syntax:
```bash
mongoimport --username naomi --authenticationDatabase admin --db sample_data inventory.json
```

#### Command Breakdown:
- `--username naomi`: Your MongoDB username
- `--authenticationDatabase admin`: Database where user was created
- `--db sample_data`: Target database name for imported data
- `inventory.json`: File to import

---

### Step 3: Import All Three Datasets

```bash
# Import inventory data
mongoimport --username naomi --authenticationDatabase admin --db sample_data inventory.json
# Enter password when prompted → Imported 1000 documents

# Import movies data
mongoimport --username naomi --authenticationDatabase admin --db sample_data movies.json
# Enter password when prompted → Imported 1000 documents

# Import orders data
mongoimport --username naomi --authenticationDatabase admin --db sample_data orders.json
# Enter password when prompted → Imported 1000 documents
```

---

### Important Notes

- You must authenticate because you created a user on the database
- `--authenticationDatabase admin` is required because the user was created on the admin database (when you ran `use admin` before creating the user)
- All datasets are imported into the `sample_data` database
- Each file contains 1000 documents

**Result:** All sample data is now imported and ready for use in the course!

---

## Debug MongoDB Deployment

### Check Logs

Look at your mongod logs (scroll to the end for errors):

```bash
# Example path from prior setup
less m1/mongod.log
```

---

### Disable Fork to See Errors in Terminal

If mongod won't start, run it without forking so errors print to the console.

```yaml
# In config file (m1.conf, etc.)
processManagement:
  fork: false
```

```bash
mongod -f m1.conf
```

---

### Inspect the Oplog (Replication Issues)

```javascript
// In mongosh
use local
db.oplog.rs.find({ op: { $ne: "n" } }).sort({ $natural: -1 }).limit(10)
```

Filters out no-ops, shows most recent operations for troubleshooting replication.

---

### Increase Log Verbosity (Temporarily)

```javascript
// Check current verbosity
db.getLogComponents()

// Increase verbosity (be cautious: higher levels can impact performance)
db.adminCommand({ setParameter: 1, logLevel: 2 })
```

---

### Search Errors Online

Copy the exact error message and search on Stack Overflow and MongoDB docs for known fixes.