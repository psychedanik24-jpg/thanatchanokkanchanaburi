# thanatchanokkanchanaburi
CREATE TABLE users ( id BIGINT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(255), email VARCHAR(255), password VARCHAR(255), role ENUM('admin','editor','viewer'), created_at TIMESTAMP NULL, updated_at TIMESTAMP NULL );
