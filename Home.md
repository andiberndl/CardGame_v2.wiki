Welcome to the CardGame_v2 wiki!

// add 
alter table tblUserCardCollection
add fkVirtualPurchase int,
foreign key(fkVirtualPurchase) references tblVirtualPurchase(idVirtualPurchase)

// add goldpacks!!!!