# Google Cloud Pub/Sub Lite

## Step-01: Introduction
In this guide, we will learn:
1. Create Lite Reservation
2. Create Lite Topic
3. Create Lite Subscription
4. Publish messages using gcloud
5. Receive and acknowledge messages using gcloud
6. Delete all Lite resources

**Why are we doing this?**  
Pub/Sub Lite is a cost-optimized version of Cloud Pub/Sub for high-volume messaging:

**Pub/Sub vs Pub/Sub Lite:**

| Feature | Pub/Sub | Pub/Sub Lite |
|---------|---------|--------------|
| **Cost** | Pay per operation | Pay for capacity (cheaper at scale) |
| **Capacity** | Automatic scaling | Pre-provisioned (reservations) |
| **Management** | Fully managed | Requires capacity planning |
| **Zones** | Regional/Global | Zonal (within region) |
| **Latency** | Low | Ultra-low |
| **Use case** | General messaging | High-volume, cost-sensitive |
| **Pricing** | $0.40/million ops | ~60% cheaper for high volume |

**When to use Pub/Sub Lite:**
- ✅ High message volume (millions/day)
- ✅ Cost optimization is priority
- ✅ Predictable traffic patterns
- ✅ Can plan capacity in advance
- ✅ Don't need global distribution

**When to use regular Pub/Sub:**
- ✅ Unpredictable traffic
- ✅ Don't want capacity planning
- ✅ Need global distribution
- ✅ Want automatic scaling
- ✅ Lower message volumes

**Key Pub/Sub Lite Concepts:**

| Concept | Description |
|---------|-------------|
| **Reservation** | Pre-provisioned throughput capacity |
| **Lite Topic** | Zonal topic with reserved capacity |
| **Lite Subscription** | Zonal subscription attached to Lite topic |
| **Throughput** | Publishing/subscribing capacity (MB/s) |
| **Zonal** | Resources tied to specific zone |

---

## Step-02: Create Lite Reservation

### Step-02-01: Understanding Lite Reservations

**What is a Lite Reservation?**
- Pre-allocated throughput capacity
- Measured in MB/s
- Regional resource (but used by zonal topics)
- Billed continuously (even if unused)
- Shared across multiple Lite topics

**Why reservations exist:**
- **Cost predictability**: Fixed monthly cost
- **Guaranteed capacity**: No throttling
- **Better pricing**: ~60% cheaper than Pub/Sub
- **Capacity planning**: Pre-provision for expected load

### Step-02-02: Create Reservation

**What we do:**

**Using Web Console:**
- Go to Cloud Pub/Sub → Pub/Sub Lite → Lite Reservations → CREATE LITE RESERVATION
- **Location:** Region: us-central1
- **ID:** litereservation1
- **Throughput:** 5 (MB/s)
- Click on **REVIEW**
- Click on **CREATE**

**Using CLI:**
```bash
# Set Project
gcloud config set project ania-levelup

# Create Lite Reservation
gcloud pubsub lite-reservations create litereservation1 \
    --location=us-central1 \
    --throughput-capacity=5

# Verify reservation creation
gcloud pubsub lite-reservations list --location=us-central1
gcloud pubsub lite-reservations describe litereservation1 --location=us-central1
```

**Why are we doing this?**  
Reservations provide the capacity foundation for Pub/Sub Lite:

**Throughput: 5 MB/s explained:**
- **5 MB/s**: Combined publish + subscribe throughput
- **Publishing**: Can publish up to 5 MB/s
- **Subscribing**: Can subscribe up to 5 MB/s
- **Combined**: Total 5 MB/s shared between operations

**Example capacity calculation:**
```
5 MB/s = 5,000 KB/s = 5,000,000 bytes/s

If average message size = 1 KB:
- Can handle 5,000 messages/second
- = 300,000 messages/minute
- = 18 million messages/hour
- = 432 million messages/day
```

**Cost comparison (approximate):**
```
Pub/Sub Lite (5 MB/s reservation):
- ~$100/month for reservation
- Flat rate regardless of usage

Regular Pub/Sub (same volume):
- $0.40 per million operations
- 432M messages/day = 13B messages/month
- = $5,200/month

Savings: ~98% for high volume!
```

**Reservation characteristics:**
- **Regional**: Created in us-central1
- **Shared**: Multiple Lite topics can use it
- **Persistent**: Billed continuously
- **Adjustable**: Can increase/decrease throughput
- **Minimum**: 1 MB/s (can't go lower)

**Important:** You're charged for reserved capacity whether you use it or not. This makes Pub/Sub Lite cost-effective only at high volumes.

---

## Step-03: Create Lite Topic

**What we do:**

**Using Web Console:**
- Go to Cloud Pub/Sub → Pub/Sub Lite → Lite Topics → CREATE LITE TOPIC
- **Location:**
  - **Region Lite Topic:** us-central1
- **ID:** litetopic1
- **Throughput:**
  - **Select a Lite resource:** litereservation1 (from the dropdown)
- **Message Storage:** LEAVE TO DEFAULTS
- REST ALL LEAVE TO DEFAULTS
- Click on **CREATE**

**Using CLI:**
```bash
# Create Lite Topic
gcloud pubsub lite-topics create litetopic1 \
    --location=us-central1-a \
    --partitions=2 \
    --per-partition-bytes=30GiB \
    --reservation-id=litereservation1

# Alternative: Let Lite auto-configure partitions
gcloud pubsub lite-topics create litetopic1 \
    --location=us-central1-a \
    --reservation-id=litereservation1

# Verify topic creation
gcloud pubsub lite-topics list --location=us-central1
gcloud pubsub lite-topics describe litetopic1 --location=us-central1-a
```

**Why are we doing this?**  
Lite topics are the messaging endpoints for Pub/Sub Lite:

**Key differences from regular Pub/Sub topics:**

**Zonal (not Regional/Global):**
- Must specify zone: us-central1-a, us-central1-b, etc.
- Tied to specific zone for lowest latency
- Higher availability requires multiple topics

**Requires reservation:**
- Must attach to a Lite reservation
- Shares throughput capacity with reservation
- Multiple topics can share one reservation

**Partitioned:**
- Topics divided into partitions (default: 2)
- Parallelizes message processing
- More partitions = higher throughput potential
- Similar to Kafka partitions

**Message storage defaults:**
- **Per-partition storage:** 30 GiB (configurable)
- **Retention:** 7 days
- **Messages deleted** after retention period or storage limit

**How topics use reservations:**
```
Reservation: litereservation1 (5 MB/s)
    ├─ litetopic1 (uses 2 MB/s)
    ├─ litetopic2 (uses 2 MB/s)
    └─ litetopic3 (uses 1 MB/s)
    
Total: 5 MB/s (at capacity)
```

**Partitioning explained:**
```
litetopic1
    ├─ Partition 0 (handles 50% of messages)
    └─ Partition 1 (handles 50% of messages)

Benefits:
- Parallel processing
- Higher throughput
- Better scaling
```

**Storage per partition:**
- Each partition stores up to 30 GiB
- Total topic storage = 30 GiB × partitions
- 2 partitions = 60 GiB total
- Oldest messages deleted when limit reached

---

## Step-04: Create Lite Subscription

**What we do:**

**Using Web Console:**
- Go to Cloud Pub/Sub → Pub/Sub Lite → Lite Subscriptions → CREATE LITE SUBSCRIPTION
- **Lite Subscription ID:** litesubscription1
- **Select a Lite resource:** litetopic1 (from the dropdown)
- REST ALL LEAVE TO DEFAULTS
- Click on **CREATE**

**Using CLI:**
```bash
# Create Lite Subscription
gcloud pubsub lite-subscriptions create litesubscription1 \
    --location=us-central1-a \
    --topic=litetopic1

# Verify subscription creation
gcloud pubsub lite-subscriptions list --location=us-central1
gcloud pubsub lite-subscriptions describe litesubscription1 --location=us-central1-a
```

**Why are we doing this?**  
Lite subscriptions provide the message consumption interface:

**Lite subscription characteristics:**

**Zonal (like topics):**
- Must be in same zone as topic
- Topic in us-central1-a → subscription in us-central1-a
- Lower latency than cross-zone

**Attached to Lite topic:**
- Receives messages from litetopic1
- Each subscription gets all messages (like regular Pub/Sub)
- Multiple subscriptions = multiple copies of each message

**Uses reservation capacity:**
- Subscribing counts toward reservation throughput
- If reservation is 5 MB/s:
  - Publishing 3 MB/s + Subscribing 2 MB/s = 5 MB/s total
  - Must not exceed reservation capacity

**Default settings:**
- **Delivery type:** Pull (only option for Lite)
- **Partition assignment:** Automatic
- **Message retention:** Inherited from topic
- **Starting position:** End of topic (new messages only)

**Pull-only delivery:**
```
Lite Subscription (litesubscription1)
    ↑ Pull only
Subscriber application
    ↓ Request messages
    ↓ Process
    ↓ Acknowledge
```

**No Push delivery** in Pub/Sub Lite:
- Only Pull subscriptions supported
- Subscribers must actively request messages
- More control over consumption rate
- Better for batch processing

---

## Step-05: Publish and Receive Messages

### Step-05-01: Publish Messages

**What we do:**
```bash
# Set Project
gcloud config set project ania-levelup

# List Lite Topics to verify
gcloud pubsub lite-topics list --location=us-central1

# Publish a single message
gcloud pubsub lite-topics publish litetopic1 \
    --location=us-central1-a \
    --message="Hello Message 1"

# Publish multiple messages
gcloud pubsub lite-topics publish litetopic1 \
    --location=us-central1-a \
    --message="Hello Message 2"

gcloud pubsub lite-topics publish litetopic1 \
    --location=us-central1-a \
    --message="Hello Message 3"

# Publish message with ordering key (for partition assignment)
gcloud pubsub lite-topics publish litetopic1 \
    --location=us-central1-a \
    --message="Ordered Message 1" \
    --ordering-key="user123"
```

**Why are we doing this?**  
Publishing tests that the Lite topic is working correctly:

**What happens when you publish:**
1. **Message sent** to litetopic1
2. **Partition assigned** (based on ordering key or round-robin)
3. **Message stored** in partition
4. **Capacity consumed** from litereservation1
5. **Available for subscribers** to pull

**Partition assignment:**
```
Without ordering key:
Message 1 → Partition 0
Message 2 → Partition 1
Message 3 → Partition 0
(Round-robin distribution)

With ordering key "user123":
All messages → Same partition
(Ensures ordering for same key)
```

**Throughput monitoring:**
- Publishing "Hello Message 1" ≈ 15 bytes
- Well under 5 MB/s reservation
- Can publish thousands per second

**Important notes:**
- Must specify zone (us-central1-a)
- Messages persist for 7 days
- No acknowledgment needed for publishing
- Publishing is synchronous (waits for confirmation)

---

### Step-05-02: Receive and Acknowledge Messages

**What we do:**
```bash
# List Lite Subscriptions to verify
gcloud pubsub lite-subscriptions list --location=us-central1

# Receive and acknowledge messages automatically
gcloud pubsub lite-subscriptions subscribe litesubscription1 \
    --location=us-central1-a \
    --auto-ack

# This will:
# 1. Connect to subscription
# 2. Pull messages
# 3. Display messages
# 4. Automatically acknowledge them
# 5. Keep listening for new messages
# Press Ctrl+C to stop

# Alternative: Receive without auto-ack (for manual processing)
gcloud pubsub lite-subscriptions subscribe litesubscription1 \
    --location=us-central1-a
# Then manually acknowledge using message IDs
```

**Expected output:**
```
┌──────────────────────────────────────┬──────────────────┐
│              DATA                    │   ORDERING_KEY   │
├──────────────────────────────────────┼──────────────────┤
│ Hello Message 1                      │                  │
│ Hello Message 2                      │                  │
│ Hello Message 3                      │                  │
│ Ordered Message 1                    │ user123          │
└──────────────────────────────────────┴──────────────────┘
```

**Why are we doing this?**  
This demonstrates the complete message flow in Pub/Sub Lite:

**Subscribe command behavior:**
1. **Connects** to litesubscription1
2. **Pulls messages** from all partitions
3. **Displays** message data and attributes
4. **Acknowledges** (with --auto-ack flag)
5. **Keeps running** waiting for new messages
6. **Press Ctrl+C** to disconnect

**Auto-acknowledgment:**
- `--auto-ack` flag automatically acknowledges messages
- Messages deleted after display
- Good for testing and simple consumers
- Production may want manual ack for error handling

**Without --auto-ack:**
- Messages displayed but not acknowledged
- Must manually acknowledge using message IDs
- Messages redelivered if not acknowledged
- Better control over processing

**Partition behavior:**
- Subscription pulls from all partitions
- Messages from different partitions can interleave
- Ordering guaranteed only within same partition
- With ordering key: messages with same key stay in order

**Real-world consumption pattern:**
```python
# Typical Python subscriber (pseudocode)
from google.cloud.pubsublite import SubscriberClient

subscriber = SubscriberClient()
streaming_pull_future = subscriber.subscribe(
    subscription_path,
    callback=process_message
)

def process_message(message):
    print(f"Received: {message.data}")
    message.ack()  # Acknowledge after processing
```

---

## Step-06: Clean Up Resources

**What we do:**
```bash
# Important: Delete in correct order!
# 1. Delete Lite Subscription first
gcloud pubsub lite-subscriptions delete litesubscription1 \
    --location=us-central1-a \
    --quiet

# 2. Delete Lite Topic second
gcloud pubsub lite-topics delete litetopic1 \
    --location=us-central1-a \
    --quiet

# 3. Delete Lite Reservation last
gcloud pubsub lite-reservations list --location=us-central1
gcloud pubsub lite-reservations delete litereservation1 \
    --location=us-central1 \
    --quiet

# Verify deletion
echo "=== Verifying Cleanup ==="
gcloud pubsub lite-subscriptions list --location=us-central1
gcloud pubsub lite-topics list --location=us-central1
gcloud pubsub lite-reservations list --location=us-central1
```

**Why are we doing this?**  
Proper cleanup prevents ongoing charges:

**Deletion order is critical:**
```
1. Subscription  (depends on topic)
   ↓
2. Topic  (depends on reservation)
   ↓
3. Reservation  (independent, but billed continuously)
```

**Why this order?**
- **Can't delete topic** with active subscriptions
- **Can't delete reservation** with active topics
- **Must work backwards** from dependencies

**Cost implications:**

**Lite Reservation (5 MB/s):**
- ~$100/month continuous charge
- **Billed even when idle**
- **Delete immediately** after testing
- Pro-rated to the minute

**Topics and Subscriptions:**
- No separate charge
- Use reservation capacity
- Can be deleted freely

**Storage charges:**
- Messages stored in topics
- $0.40 per GB-month
- Minimal for testing
- Deleted with topic

**Important:** If you forget to delete the reservation, you'll be charged ~$100/month even if you're not using it. Always verify deletion!

---

## Step-07: Understanding Pub/Sub Lite Architecture

**What we learned:**

**Component relationships:**
```
Region: us-central1
    └─ Reservation: litereservation1 (5 MB/s)
           └─ Zone: us-central1-a
                  └─ Topic: litetopic1
                         ├─ Partition 0
                         └─ Partition 1
                                └─ Subscription: litesubscription1
                                       └─ Subscriber (your app)
```

**Data flow:**
```
Publisher
    ↓ Publish message
Topic (litetopic1)
    ↓ Route to partition
Partition (0 or 1)
    ↓ Store message
Subscription (litesubscription1)
    ↓ Pull request
Subscriber receives message
    ↓ Process
    ↓ Acknowledge
Message deleted
```

**Capacity planning:**
```
Reservation: 5 MB/s total capacity
    ├─ Publishing: 2 MB/s used
    ├─ Subscribing: 2 MB/s used
    └─ Available: 1 MB/s remaining

Monitor and adjust as needed!
```

---

## Summary

In this tutorial, you learned:
- **Lite Reservations**: Pre-provisioned throughput capacity
- **Lite Topics**: Zonal topics with partitions
- **Lite Subscriptions**: Pull-only message consumption
- **Publishing**: Sending messages to Lite topics
- **Subscribing**: Receiving and acknowledging messages
- **Cost optimization**: ~60% cheaper for high volumes

**Key Concepts:**

| Concept | Pub/Sub | Pub/Sub Lite |
|---------|---------|--------------|
| **Pricing** | Per operation | Per capacity |
| **Scaling** | Automatic | Manual (reservations) |
| **Location** | Regional/Global | Zonal |
| **Partitions** | No | Yes (like Kafka) |
| **Min latency** | Low | Ultra-low |
| **Best for** | Variable load | High, steady load |

**Architecture Comparison:**

**Regular Pub/Sub:**
```
Publishers → Topic (regional) → Subscriptions → Subscribers
- Automatic scaling
- Pay per operation
- No capacity planning
```

**Pub/Sub Lite:**
```
Publishers → Reservation → Topic (zonal) → Partitions → Subscription → Subscribers
- Manual capacity planning
- Pay for reserved capacity
- Lower cost at scale
```

**Cost Comparison Example:**

**Scenario:** 10 billion messages/month (1 KB each)

**Regular Pub/Sub:**
```
Publishing: 10B × $0.40/million = $4,000
Storage: 10 TB-hours × $0.27/GB = $270
Total: ~$4,270/month
```

**Pub/Sub Lite (10 MB/s reservation):**
```
Reservation: ~$200/month
Storage: Minimal (messages consumed quickly)
Total: ~$200/month

Savings: ~95%!
```

**When Pub/Sub Lite Makes Sense:**

✅ **Use Pub/Sub Lite when:**
- Message volume > 1 million/day
- Predictable, steady traffic
- Can plan capacity
- Cost is primary concern
- Single region is acceptable
- Can handle zonal resource management

❌ **Use Regular Pub/Sub when:**
- Variable, unpredictable traffic
- Low message volumes
- Need global distribution
- Want automatic scaling
- Don't want capacity planning
- Need simplicity over cost

**Production Best Practices:**

1. **Capacity planning:**
   - Monitor actual throughput
   - Start with conservative reservation
   - Increase as needed
   - Consider peak traffic × 1.5

2. **Partitioning:**
   - More partitions = higher throughput
   - Use ordering keys for related messages
   - Balance partition count vs cost

3. **Monitoring:**
   - Track publish/subscribe rates
   - Monitor reservation utilization
   - Set alerts for capacity limits
   - Watch for throttling

4. **Cost optimization:**
   - Right-size reservations
   - Delete unused resources
   - Use Pub/Sub for low-volume topics
   - Use Lite for high-volume topics

5. **High availability:**
   - Deploy topics in multiple zones
   - Use multiple subscriptions
   - Implement retry logic
   - Monitor partition health

**Common Pitfalls:**

❌ **Forgetting to delete reservation**
- Continuous billing
- Can cost $100s/month
- Set calendar reminder to check

❌ **Wrong delete order**
- Can't delete topic with subscriptions
- Can't delete reservation with topics
- Always delete bottom-up

❌ **Undersizing reservation**
- Throttling occurs
- Messages delayed
- Monitor and adjust

❌ **Using Lite for low volumes**
- More expensive than regular Pub/Sub
- Extra complexity not worth it
- Use regular Pub/Sub instead

**Next Steps:**

After mastering Pub/Sub Lite basics, you can:
- Implement production subscribers in Python/Java
- Configure ordering keys for message ordering
- Set up monitoring and alerting
- Optimize partition counts
- Integrate with Dataflow for stream processing
- Implement exactly-once processing patterns
- Build event-driven architectures

**Key Takeaway:** Pub/Sub Lite is a cost-optimized messaging service for high-volume, predictable workloads. It requires capacity planning (reservations) and zonal resource management but can save 60-95% on messaging costs compared to regular Pub/Sub. Use it when you have high message volumes and can predict capacity needs; use regular Pub/Sub for variable, low-volume, or globally-distributed workloads.
