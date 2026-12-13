# Activity 6 – API Gateway and Best Practices

## 1. What is an API Gateway?

An API Gateway is a middleman between clients and microservices.

### Functions of API Gateway

1. Provides one entry point for clients.
2. Routes requests to the appropriate service.
3. Supports authentication and rate limiting.

### Example

When a customer places an order, the API Gateway routes the request to the Order Service.

## 2. Five Microservices Best Practices

### 1. Single Responsibility
Each microservice should perform only one specific task.

### 2. Loose Coupling
Microservices should work independently with minimum dependency on other services.

### 3. Independent Deployment
Each microservice should be deployed separately.

### 4. Fault Isolation
If one service fails, other services should continue working.

### 5. Independent Scaling
Each microservice should be scaled independently based on its workload.

## Conclusion

An API Gateway provides a common entry point for clients and routes requests to the correct microservices. Following microservices best practices improves flexibility, reliability, and scalability.