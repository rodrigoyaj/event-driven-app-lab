# Creating an Event-Driven Application Using Amazon EventBridge Lab

## Overview

This document describes the main steps performed to configure an event-driven application using Amazon EventBridge.

Most of the AWS services required for this lab were already provisioned, so the work focused mainly on configuring the event bus, creating rules, defining event patterns, and validating event routing.

---

## 1. Creating the Event Bus

First, I created the **Orders** event bus.

![new_event_bus](evidence/new_event_bus.png)

---

## 2. Creating the First Event Rule

Next, I created a rule with an event pattern to match the events that needed to be routed.

![event_pattern](evidence/event_pattern.png)

![new_event_rule](evidence/new_event_rule.png)

The target for this rule was the CloudWatch Logs group:

`/aws/events/orders`

---

## 3. Canadian Orders Routing

The **CanadianOrders** rule was created using an event pattern that routes matching events to an API Gateway endpoint.

A Lambda function linked to the API Gateway receives the request and writes the payload into a CloudWatch Logs group.

![ca_event_rule](evidence/ca_event_rule.png)

![ca_event_pattern](evidence/ca_event_pattern.png)

### Validation

I sent a test event and checked the logs to confirm that the event was successfully routed.

![ca_send_event](evidence/ca_send_event.png)

![ca_log_confirmation](evidence/ca_log_confirmation.png)

---

## 4. Priority US Orders Routing

A **PriorityUSOrders** rule was also created using an event pattern that routes events to another API Gateway endpoint.

A Lambda function linked to the API Gateway writes the received payload into a CloudWatch Logs group.

![p_event_rule](evidence/p_event_rule.png)

![p_event_pattern](evidence/p_event_pattern.png)

### Validation

I tested the event and verified the logs to confirm successful routing.

![p_send_event](evidence/p_send_event.png)

![p_log_confirmation](evidence/p_log_confirmation.png)

---

## 5. Standard US Orders

A similar configuration was implemented for standard US orders.

This section was not documented separately because the process was equivalent to the previous rules.

---

## 6. Loyalty Program Integration

The **LoyaltyProgram** rule was created with the following event pattern.

![l_event_rule](evidence/l_event_rule.png)

![l_event_patter](evidence/l_event_patter.png)

### Sending the Event

Then, an event was sent for testing.

![l_send_event](evidence/l_send_event.png)

### DynamoDB Verification

Behind the scenes, a Lambda function stores information in DynamoDB.

I verified that the data was successfully written.

![db_confirmation](evidence/db_confirmation.png)

---

## Conclusion

Finally, I confirmed that the EventBridge configuration was working as expected.

The lab demonstrated how EventBridge rules can route events to different AWS targets depending on event patterns, enabling event-driven integrations across multiple services.