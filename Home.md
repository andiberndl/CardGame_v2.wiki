Welcome to the CardGame_v2 wiki!

// add 
alter table tblUserCardCollection
add fkVirtualPurchase int,
foreign key(fkVirtualPurchase) references tblVirtualPurchase(idVirtualPurchase)

// add goldpacks!!!!

// create views
create view vAllSoldPacks as
select count(fkCardPack) as [count], packname
from tblVirtualPurchase join tblCardPack on idCardPack = fkCardPack
group by fkCardPack, packname;

create view vSoldCardPacks as
select count(fkCardPack) as [count], packname
from tblVirtualPurchase join tblCardPack on idCardPack = fkCardPack
where numcards <> 0
group by fkCardPack, packname

create view vSoldRubyPacks as
select count(fkCardPack) as [count], packname
from tblVirtualPurchase join tblCardPack on idCardPack = fkCardPack
where numcards = 0
group by fkCardPack, packname