# 1. Curl
## application/json
```
curl  -v \
--cookie "session=.eJwlzDEOwjAMAMC_eO7gxG7i9DPIdmxRCRhaMSH-DojxlnvBJY84r7Cl3s5Y4HnGcdknbKDzvj9ggb9ozigahBOtp5Ewj2zcTbzxwBJWeiFcR4qhjdSJmeaC2RR7KzHI0kttyhWxig1BN16rK1JBl2q2cneSyviNhs7svy66qa8E7w8bWDDW.YLibzA.koOoHdu5o1YJ4-QZrm-B7lXSfPk" \
-X POST \
-H "Content-Type: application/json" \
-d '{"subject_id": 102, "course_id": "MC_10200000446392", "page": 1}' \
    http://localhost:5000/micro-course/search
```
## form 
```
curl  -v \
--cookie "session=.eJwlzDEOwjAMAMC_eO7gxG7i9DPIdmxRCRhaMSH-DojxlnvBJY84r7Cl3s5Y4HnGcdknbKDzvj9ggb9ozigahBOtp5Ewj2zcTbzxwBJWeiFcR4qhjdSJmeaC2RR7KzHI0kttyhWxig1BN16rK1JBl2q2cneSyviNhs7svy66qa8E7w8bWDDW.YLibzA.koOoHdu5o1YJ4-QZrm-B7lXSfPk" \
-X POST  \
-F "subject_id=102" -F "course_id=MC_10200000446392" -F "page=1" \
    http://localhost:5000/micro-course/search
```