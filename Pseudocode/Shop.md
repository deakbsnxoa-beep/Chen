START

INPUT N

SET ยอดรวม = 0

SET i = 1

WHILE i <= N DO

INPUT จํานวนเงิน

SET ยอดรวม = ยอดรวม + จํานวนเงิน

SET i = i + 1

END WHILE

IF ยอดรวม >= 1000 THEN

SET ส่วนลด = ยอดรวม * 0.05

ELSE

SET ส่วนลด = 0

END IF

SET ยอดสุทธิ = ยอดรวม ส่วนลด

OUTPUT ยอดรวม

OUTPUT ส่วนลด

OUTPUT ยอดสุทธิ

END