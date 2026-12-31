# Progress Log 41

## Overview
Continuing my internship at ProLab R, I started the **Backend Development: Node.js, Express, MongoDB & REST APIs** course and worked through **Chapter 1: Introduction to Server-Side Development**.

## Resource
- **Course:** Backend Development: Node.js, Express, MongoDB & REST APIs
- **Chapter:** Chapter 1, Introduction to Server-Side Development
- **Covered:** Client-server architecture, introduction to server-side languages, and what happens when you enter a URL in your browser

## Daily Progress Log

**Monday - 28.12.2026**
- Started the **Backend Development** course and **Chapter 1**
- Learned about **client-server architecture**:
  - Divides tasks between **clients** (service requesters, such as browsers and mobile apps) and **servers** (service providers, such as web and database servers)
  - Communication follows the **request-response model**, using protocols like HTTP/HTTPS, FTP, and SQL
- Learned the **architecture types**:
  - **2-tier:** direct client-server interaction for simple web apps
  - **3-tier:** separate presentation, application, and database layers
  - **N-tier:** extra layers such as middleware for complex enterprise apps
- Noted the **advantages** (scalability, centralised maintenance, resource sharing) and **disadvantages** (single point of failure, performance bottlenecks, security risks)

**Tuesday - 29.12.2026**
- Learned about **server-side languages**, which run on web servers to handle requests, manage databases, and generate dynamic content
- Reviewed **popular languages**: **PHP**, **JavaScript (Node.js)** for real-time apps and RESTful APIs, Python, Ruby, Java, and C#
- Studied the **key concepts**: request handling, dynamic content generation, database interaction, and session management
- Noted the **advantages** (security, performance, consistency) and **disadvantages** (higher server load and latency)

**Wednesday - 30.12.2026**
- Completed **what really happens when you enter a URL in your browser**:
  - **DNS resolution:** the URL is split into protocol, domain, and path, and the domain is resolved to an IP address
  - **Connection and request:** a TCP/IP 3-way handshake (plus TLS/SSL for HTTPS), then an HTTP request with method, path, headers, and an optional body
  - **Server response:** the server returns an HTTP response with a status code, headers, and content
  - **Browser rendering:** the browser builds the DOM, applies CSS, runs JavaScript, and paints the page

## Key Takeaways
- Client-server architecture splits work between clients and servers, and the tier models suit different levels of complexity
- Server-side languages handle requests, dynamic content, database interaction, and session management
- Loading a web page involves DNS resolution, a TCP (and TLS) connection, an HTTP request and response, and browser rendering

## Next Steps
- Continue with **Basics of Node.js** in Chapter 1
- Practise the request-response flow by inspecting requests in the browser's developer tools
