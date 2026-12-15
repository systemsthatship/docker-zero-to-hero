# Lab 04 – Docker Volume Backup and Restore

**Series:** Docker Zero to Hero  
**Project:** System That Ships  
**Topic:** Docker Volume Backup and Restore  
**Directory:** `04-Backup-and-Restore`

---

## 1. Lab Objective

In this lab, we will learn how to back up and restore Docker volumes.

Docker volumes persist data independently of container lifecycles. However, for disaster recovery, migration, or data protection, we need a reliable backup and restore strategy.

### What We Will Learn

- Create and manage Docker volumes.
- Store persistent data inside volumes.
- Inspect Docker volume information.
- Back up Docker volumes using `tar`.
- Store backups on the host machine.
- Remove existing volumes.
- Restore data into newly created volumes.
- Verify restored data.

## 2. Architecture

```text
                  Docker Host
                      |
           +----------+----------+
           |                     |
        lab-data               app-data
           |                     |
        note.txt              message.txt
           |                     |
           +----------+----------+
                      |
                    BACKUP
                      |
             +--------+--------+
             |                 |
        lab-data.tgz      app-data.tgz
             |                 |
             +--------+--------+
                      |
                    RESTORE
                      |
           +----------+----------+
           |                     |
       lab-restored          app-restored
           |                     |
           +----------+----------+
                      |
                 Verification
```

## 3. Create the Lab Directory

```bash
mkdir 04-Backup-and-Restore

cd 04-Backup-and-Restore/

ls
```

## 4. Create Docker Volumes

Create a Docker volume named `lab-data`.

```bash
docker volume create lab-data
```

List all available Docker volumes:

```bash
docker volume ls
```

Inspect the existing `app-data` volume:

```bash
docker volume inspect app-data
```

> Note: This command assumes that `app-data` already exists from an earlier lab.

## 5. Create Persistent Data Inside a Volume

Write a sample file into the `lab-data` volume.

```bash
docker run --rm \
  -v lab-data:/data \
  alpine sh -c 'echo hello > /data/note.txt'
```

### Understand the Command

| Parameter | Description |
|---|---|
| `docker run` | Starts a temporary container |
| `--rm` | Automatically removes the container after execution |
| `-v lab-data:/data` | Mounts the Docker volume |
| `alpine` | Uses a lightweight Linux image |
| `sh -c` | Executes a shell command |
| `echo hello` | Writes sample content |
| `/data/note.txt` | File stored inside the mounted volume |

Verify the data:

```bash
docker volume ls

docker run --rm \
  -v lab-data:/data \
  alpine cat /data/note.txt
```

**Expected Output:**

```text
hello
```

The temporary container is removed, but the volume and its data remain.

## 6. Inspect Existing Volume Data

Inspect the existing `app-data` volume:

```bash
docker volume inspect app-data
```

List files inside the volume:

```bash
docker run --rm \
  -v app-data:/data \
  alpine ls -l /data
```

Read the existing message file:

```bash
docker run --rm \
  -v app-data:/data \
  alpine cat /data/message.txt
```

Verify the `lab-data` volume:

```bash
docker run --rm \
  -v lab-data:/data \
  alpine cat /data/note.txt
```

> **Important:** With Docker Desktop and WSL2, avoid assuming that `/var/lib/docker/volumes` is directly accessible from your Ubuntu filesystem. Use a temporary container to inspect volume contents.

## 7. Back Up Docker Volumes

We will use the `tar` utility to create compressed backup archives.

### 7.1 Back Up lab-data

```bash
docker run --rm \
  -v lab-data:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/lab-data.tgz -C /data .
```

### 7.2 Back Up app-data

```bash
docker run --rm \
  -v app-data:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/app-data.tgz -C /data .
```

### Understand the Backup Command

| Parameter | Description |
|---|---|
| `--rm` | Removes the temporary backup container |
| `-v lab-data:/data` | Mounts the source volume |
| `-v "$PWD":/backup` | Mounts the current directory |
| `tar czf` | Creates a compressed TAR archive |
| `/backup/lab-data.tgz` | Destination backup archive |
| `-C /data` | Changes to the volume directory before archiving |
| `.` | Includes all files and directories |

### Verify Backup Files

```bash
ls -lh
```

Expected files:

```text
lab-data.tgz
app-data.tgz
```

Inspect the archive contents:

```bash
tar -tzf lab-data.tgz

tar -tzf app-data.tgz
```

## 8. Remove Existing Containers and Volumes

Before restoring, we will simulate a data recovery scenario.

### 8.1 Inspect Containers

```bash
docker ps -a
```

### 8.2 Remove Lab Containers

```bash
docker rm -f restore-vol restore-t1 2>/dev/null || true
```

### 8.3 Remove Original Volumes

```bash
docker volume ls
```

Remove the original volumes:

```bash
docker volume rm app-data lab-data
```

Verify:

```bash
docker volume ls
```

> **WARNING:** Removing Docker volumes permanently deletes their stored data. Ensure the backup archives exist and are valid before proceeding.

Avoid using `docker kill $(docker ps -q)` or `docker rm $(docker ps -qa)` for this exercise because they can affect unrelated containers.

## 9. Restore Docker Volumes

Now we will recreate the volumes and restore the backed-up data.

### 9.1 Create New Volumes

```bash
docker volume create lab-restored

docker volume create app-restored
```

Verify:

```bash
docker volume ls
```

### 9.2 Restore lab-data

```bash
docker run --rm \
  -v lab-restored:/data \
  -v "$PWD":/backup \
  alpine tar xzf /backup/lab-data.tgz -C /data
```

### 9.3 Restore app-data

```bash
docker run --rm \
  -v app-restored:/data \
  -v "$PWD":/backup \
  alpine tar xzf /backup/app-data.tgz -C /data
```

### Understand the Restore Command

| Parameter | Description |
|---|---|
| `lab-restored:/data` | Destination Docker volume |
| `"$PWD":/backup` | Directory containing backup archives |
| `tar xzf` | Extracts a compressed TAR archive |
| `/backup/lab-data.tgz` | Source backup file |
| `-C /data` | Extracts into the destination volume |

## 10. Verify Restored Data

### Check lab-restored

```bash
docker run --rm \
  -v lab-restored:/data \
  alpine ls -l /data
```

Read the restored file:

```bash
docker run --rm \
  -v lab-restored:/data \
  alpine cat /data/note.txt
```

**Expected Output:**

```text
hello
```

### Check app-restored

```bash
docker run --rm \
  -v app-restored:/data \
  alpine ls -l /data
```

Read the restored message:

```bash
docker run --rm \
  -v app-restored:/data \
  alpine cat /data/message.txt
```

Expected output depends on the original contents of `app-data`.

## 11. Mount Restored Volumes into a Container

Mount both restored volumes into a single NGINX container.

```bash
docker run -it \
  --name restore-t1 \
  -v lab-restored:/lab \
  -v app-restored:/app \
  nginx bash
```

Inside the container, execute:

```bash
ls -l /lab

ls -l /app

cat /lab/note.txt

cat /app/message.txt
```

Exit the container:

```bash
exit
```

Remove the container without deleting the volumes:

```bash
docker rm -f restore-t1
```

## 12. Final Lab Verification

List Docker volumes:

```bash
docker volume ls
```

Expected volumes:

```text
DRIVER    VOLUME NAME
local     lab-restored
local     app-restored
```

Check backup files:

```bash
ls -lh *.tgz
```

At this point, we have successfully demonstrated:

- Persistent storage using Docker volumes.
- Creating compressed volume backups.
- Removing original volumes.
- Creating new volumes.
- Restoring data from backup archives.
- Verifying restored data inside containers.

## 13. Docker Commands – Quick Reference

| Command | Purpose |
|---|---|
| `docker volume create` | Create a volume |
| `docker volume ls` | List volumes |
| `docker volume inspect` | Inspect volume metadata |
| `docker volume rm` | Remove a volume |
| `docker volume prune` | Remove unused volumes |
| `docker run --rm` | Run a temporary container |
| `docker exec -it` | Execute a command inside a running container |
| `docker ps -a` | List all containers |
| `tar czf` | Create a compressed archive |
| `tar xzf` | Extract a compressed archive |

## 14. Key Takeaways

### 1. Containers Are Ephemeral; Volumes Are Persistent

Removing a container does not automatically remove its named volumes.

### 2. Docker Volumes Need a Backup Strategy

Persistent storage alone does not protect data against accidental deletion or infrastructure failures.

### 3. TAR Provides a Simple Backup and Restore Mechanism

A temporary Alpine container can mount a Docker volume and create a compressed archive without requiring direct host access to Docker's internal volume directory.

### 4. Backups Should Be Stored Independently

For production environments, store backup archives outside the Docker host, ideally in remote object storage.

### 5. Always Verify Backups

A successful archive command does not guarantee recoverability. Test restoration regularly.

## 15. What's Next?

In the next stage of our Docker learning journey, we can explore:

- Docker networking fundamentals.
- Container-to-container communication.
- Custom Docker networks.
- Network isolation.
- Service discovery.

---

**System That Ships**

*Learn. Build. Ship.*

Docker Zero to Hero | Hands-on Engineering Labs
