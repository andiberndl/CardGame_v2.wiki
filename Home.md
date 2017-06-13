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

//Links vor Charts
https://stackoverflow.com/questions/22680350/how-to-use-google-chart-using-dynamic-data-from-json

http://www.c-sharpcorner.com/UploadFile/4d9083/how-to-create-google-charts-in-Asp-Net-with-json879/


//proc for packChart
create proc pPackChart
as
begin
select count(*) as amount, packname
from tblVirtualPurchase join tblCardPack on idCardPack = fkCardPack
group by packname
end


