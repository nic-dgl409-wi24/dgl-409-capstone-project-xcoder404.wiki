# Project overview

1. **Project Summary:**
   UrbanGlide aims to develop a comprehensive e-scooter rental platform catering to urban commuters seeking convenient and sustainable transportation options.

2. **Target Audience:**
   The target audience includes city dwellers and tourists looking for efficient and eco-friendly mobility solutions in urban areas.

3. **Main Problem:**
   The main problem we aim to address is the last-mile transportation challenge, where traditional modes of transportation may be inconvenient or inefficient for short-distance travel.

4. **Project Objectives:**
   - Develop a user-friendly e-scooter rental platform.
   - Provide convenient and sustainable transportation options for urban commuters.
   - Improve accessibility and efficiency of short-distance travel in urban areas.
   - Enhance user experience and promote eco-friendly mobility solutions.

# 2. User stories

1. As a commuter named Sarah, I want to locate nearby e-scooter rental stations so that I can easily access them for my daily commute.
2. As a tourist named John, I want to view rental options and pricing details to plan my sightseeing itinerary efficiently.
3. As a user named Emily, I want to reserve an e-scooter in advance to ensure availability during peak hours.
4. As a customer named Alex, I want to track my rental history and payment receipts for budget management and record-keeping purposes.
5. As a city official named David, I want to monitor e-scooter usage data to assess demand patterns and optimize placement of rental stations.

# 3. Feature Prioritization (MoSCoW Method):

- Must-have:
  - User registration and authentication
  - Rental station locator with real-time availability
  - Booking and reservation functionality
- Should-have:
  - Rental history and payment tracking
  - Integration with payment gateways
  - Provide transportation options
- Could-have:
  - Advanced user profile customization
  - Loyalty program for frequent users
- Won't-have:
  - Augmented reality navigation integration
  - Integration with third-party smart city systems

# 4. Wireframes

### [Wireframe link](https://www.figma.com/file/nzw1iTyzltkAQ4oyxtQuct/Untitled?type=design&node-id=0%3A1&mode=design&t=AbMdb0wC92V0H1c1-1)

## Home page
![Home page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-xcoder404/assets/68740576/dbd9e29c-be19-4e92-ac9e-7a1c234b10c9)

## About us
![About us](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-xcoder404/assets/68740576/5716bb01-92d8-49b6-a118-61653a159131)

## Blog page
![Blog page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-xcoder404/assets/68740576/a26550b6-483e-4d3f-84bc-5ea4367e02dc)

## Vehicles page
![vehicles page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-xcoder404/assets/68740576/7588fc72-f349-4c98-97aa-81bd912f8783)


## contct us page

![Contact Us page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-xcoder404/assets/68740576/39aa9b01-dc9b-49c5-9772-11a7303ed7e4)


# 5. Data Model:

![ERD](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-xcoder404/assets/68740576/10b164cd-b6aa-4e8e-bac6-e94a1ab06f36)

**Entities:** User, Rental Station, E-scooter, Rental Booking


**Relationships:**
  - User to Rental Booking (One-to-Many)
  - Rental Station to E-scooter (One-to-Many)
  - Rental Booking to E-scooter (Many-to-One)

# 6. Tech Stack:

**Frontend:** HTML, CSS, JavaScript

**Backend:** Node.js, Express.js

**Database:** MongoDB

**Authentication:** JSON Web Tokens (JWT)

**Payment Integration:** Stripe API


# 7. Development Timeline

1. February 19 - February 25: Frontend Development

- Develop homepage layout and design
- Implement user registration and authentication
- Build rental station locator functionality

2. February 26 - March 3: Backend Development

- Set up server infrastructure
- Implement database schema and models
- Develop API endpoints for user management and rental bookings

3. March 4 - March 10: Integration and Testing


- Integrate frontend and backend components
- Perform unit testing and debugging
- Conduct user acceptance testing

4. March 11 - March 17: Refinement and Optimization

- Fine-tune user interface and user experience
- Optimize performance and responsiveness
- Address any remaining bugs or issues

5. March 18 - March 24: Deployment and Launch

- Prepare for production deployment
- Deploy application to live servers
- Monitor application performance and stability

6. March 25 - March 31: Post-launch Support and Maintenance

- Address any post-launch issues or bugs
- Gather user feedback and implement improvements
- Plan for future updates and feature enhancements

# 8. Challenges and Risks:

**Regulatory compliance:** Ensuring adherence to local regulations and obtaining necessary permits for operating e-scooter rentals.

**Scalability:** Handling potential scalability issues as user demand grows and expanding the platform to new cities.

**User safety:** Implementing safety measures and guidelines to prevent accidents and ensure responsible riding behavior.