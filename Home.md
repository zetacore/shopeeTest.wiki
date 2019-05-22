Database Query

CREATE TABLE public.foreign_exchange
(
    id character varying,
    date date[],
    mark_for_delete boolean,
    PRIMARY KEY (id)
)

CREATE TABLE public.exchange_rate
(
    id character varying,
    mark_for_delete boolean,
    exchange_from character varying,
    exchange_to character varying,
    rate double precision,
    parent character varying,
    PRIMARY KEY (id),
    FOREIGN KEY (parent)
        REFERENCES public.foreign_exchange (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)