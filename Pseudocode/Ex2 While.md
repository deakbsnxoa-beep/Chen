START
 TNRUT quantity
 SET total = quantity * 30
 IF quantity >= 4 THEN 
    SET discount = total
ELSE
    SET discount = 0
END IF
SET net = total - discount
OUT total
OUT discount
OUT net
END

START
    TNRUT total
    IF total >= 500 THEN
        OUT "ส่งฟรี"
    ELSE
        OUT "มีค่าส่ง"
    END IF
END