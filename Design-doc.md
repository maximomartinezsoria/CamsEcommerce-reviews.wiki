## Definitions and acronyms

- AWS: Amazon Web Services
- API: application program interface
- MIT License: permissive license by Massachusetts Institute of Technology used in open-source software.
- Write Back cache: when a record is updated, the system will update the cache and send the response. Then, it will update the database asynchronously.

## Abstract

The company CamsEcommerce needs a system ****that ****allows photographers to write reviews about cameras. 

They need an API with the following requirements:

- Upload reviews.
- Get reviews.
- Only editors can upload reviews. Readers won't need an account.

We are also aware of some other important information:

- Hundreds of thousands of clients.
- The company distributes mainly within the US.
- It has clients in Europe.
- The editors are based in Latin America and they are 10 people.

## Goals/Objectives

Create a suitable system architecture which would provide a great experience taking care of the following points:

- Low latency for readers in the US.
- Low latency for editor in Latin America.
- Support for hundreds of thousands of users.

## Stakeholders

Project owner: [@Maximo Martinez Soria](https://github.com/maximomartinezsoria)

Open-source community: anyone interested in using this software for the purposes allowed by MIT License.

## Assumptions

- This is a **high level** design and is not meant to hold specifics of implementation regarding the different components proposed for the system.

## Supported use cases

- As an editor, I'd like to upload a review for a camera.
- As an editor, I'd like to update and delete a review.
- As an unregistered user, I'd like to read the reviews.

## Out of scope

- As an unregistered user, I'd like to comment a review.
- As an unregistered user, I'd like to rate a review.
- As an unregistered user, I'd like to follow the reviews of a specific editor.

## Proposal

### Architecture

The proposed system will use a **serverless** approach using AWS.

Will have a cluster of relational databases with a master - slave architecture and a cache using a  **Write back** strategy.

Also, we rely on the Auth Service to authenticate and check that the user who is trying to make a change in the database is a valid editor.

### Diagram

![Diagram](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fe1ea4667-58d0-463e-ba56-372cb26c7638%2FDiagram.jpg?table=block&id=3f529e0e-5708-4bd4-95b8-a722902d96d8&width=1780&userId=&cache=v2)