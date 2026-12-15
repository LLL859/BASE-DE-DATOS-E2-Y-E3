CREATE TABLE Pedido (
    numero_pedido INT PRIMARY KEY,
    fecha_hora_creacion DATETIME NOT NULL,
    nombre_cliente VARCHAR(100),
    numero_factura INT NULL,
    estado VARCHAR(20)
);

CREATE TABLE Pizza (
    codigo_pizza INT PRIMARY KEY,
    nombre_pizza VARCHAR(100),
    precio DECIMAL(10, 5)
);


CREATE TABLE DetallePedido (
    numero_pedido INT NOT NULL,
    codigo_pizza INT NOT NULL,
    cantidad INT NOT NULL,

    PRIMARY KEY (numero_pedido, codigo_pizza),

    FOREIGN KEY (numero_pedido)
        REFERENCES Pedido(numero_pedido),

    FOREIGN KEY (codigo_pizza)
        REFERENCES Pizza(codigo_pizza)
);

INSERT INTO Pedido (
    numero_pedido,
    fecha_hora_creacion,
    nombre_cliente,
    numero_factura,
    estado
)
VALUES (
    1,
    NOW(),
    'María Cortez',
    NULL,
    NULL
);

UPDATE Pedido
SET numero_factura = 6451,
    estado = 'facturado'
WHERE nombre_cliente = 'María Cortez';

DELETE FROM DetallePedido
WHERE numero_pedido = 1
   and codigo_pizza= 3;

select
  p.nombre_cliente,
  SUM(dp.cantidad * pi.precio) As 
total_gastado
FROM pedido p
INNER JOIN DetallePedido dp
   on p.numero_pedido = dp.numero_pedido
INNER JOIN Pizza pi
   on dp.codigo_pizza = pi.codigo_pizza
GROUP BY p.nombre_cliente
ORDER BY total_gastado DESC;
