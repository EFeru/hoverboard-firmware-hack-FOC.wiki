```mermaid
flowchart TB
    subgraph Mainboard
      direction LR;
      board(Mainboard);

      GCCB33[3.3v];
      style GCCB33 color:red;
      GCCB5[5v];
      style GCCB5 color:red;
      direction LR;
      subgraph USART2
        direction LR;
        GCCB2[15v];
        style GCCB2 color:red;
        TXB2[TX];
        style TXB2 color:green;
        RXB2[RX];
        style RXB2 color:blue;
        GNDB2[GND];
        style GNDB2 color:black;
      end
      subgraph USART3     
        direction LR;
        GCCB3[15v];
        style GCCB3 color:red;
        TXB3[TX];
        style TXB3 color:green;
        RXB3[RX];
        style RXB3 color:blue;
        GNDB3[GND];
        style GNDB3 color:black;
      end
    end
    subgraph Arduino 3v
      direction LR;

      A1(Arduino 3v);

      GCCA1[3v];
      style GCCA1 color:red;
      TXA1[TX];
      style TXA1 color:green;
      RXA1[RX];
      style RXA1 color:blue;
      GNDA1[GND];
      style GNDA1 color:black;
    end
    
    subgraph Arduino 5v
      direction LR;
      A2(Arduino 5v);
      
      GCCA2[5v];
      style GCCA2 color:red;
      TXA2[TX];
      style TXA2 color:green;
      RXA2[RX];
      style RXA2 color:blue;
      GNDA2[GND];
      style GNDA2 color:black;
    end

    GCCB33 --- GCCA1;
    linkStyle 0 stroke:red;
    TXB2 --- RXA1;
    linkStyle 1 stroke:green;
    RXB2 --- TXA1;
    linkStyle 2 stroke:blue;
    GNDB2 --- GNDA1;
    linkStyle 3 stroke:black;

    GCCB5 --- GCCA2;
    linkStyle 4 stroke:red;
    TXB3 --- RXA2;
    linkStyle 5 stroke:green;
    RXB3 --- TXA2;    
    linkStyle 6 stroke:blue;
    GNDB3 --- GNDA2;
    linkStyle 7 stroke:black;
```