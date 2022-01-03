-Server su gAdmin
login: user 1234


CREATE TABLE Ragazzo (
    Hobby varchar(255) NOT NULL,
	Indirizzo varchar(255) NOT NULL,
    Passwd varchar(255) NOT NULL,
	NrTelefono varchar(255) NOT NULL,
	Personafk  varchar(255) NOT NULL,
    PRIMARY KEY (Personafk),
    FOREIGN KEY (Personafk) REFERENCES Persona(Cf)
);
