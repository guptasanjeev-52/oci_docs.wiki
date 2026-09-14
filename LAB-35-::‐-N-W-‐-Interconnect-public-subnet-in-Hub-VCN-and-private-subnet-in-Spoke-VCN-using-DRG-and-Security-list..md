# Public Subnet in Hub_vcn_manually & Private Subnet in Spoke_vcn_manually (Interconnecting using DRG and SL)

## Firstly in the Hub_vcn_manually (public security list) 

<img width="1314" height="433" alt="image" src="https://github.com/user-attachments/assets/f76f84f5-cac9-45d2-83bb-1405cd4024df" />
<img width="1314" height="355" alt="image" src="https://github.com/user-attachments/assets/aa12ae4a-e183-4d14-b848-1d05e2cbfeab" />
<img width="955" height="251" alt="image" src="https://github.com/user-attachments/assets/3cd63bb4-4f40-450e-8370-cb8822bec6d5" />
**INGRESS RULE..**
<img width="1323" height="407" alt="image" src="https://github.com/user-attachments/assets/612e101f-9cd1-42c1-b365-882a369343be" />
 **EGRESS RULE..**
<img width="1270" height="312" alt="image" src="https://github.com/user-attachments/assets/305d15a0-9c76-4fbf-8e5c-9975a2d16392" />

## Secondly Adding Custom Security List to Private Subnet of spoke_vcn_manually...

<img width="1122" height="436" alt="image" src="https://github.com/user-attachments/assets/24ac67b0-ba5b-44bf-aa16-6f60266e029f" />
<img width="1300" height="517" alt="image" src="https://github.com/user-attachments/assets/577a7302-eea5-404d-babc-34c3925fd6d1" />
<img width="469" height="90" alt="image" src="https://github.com/user-attachments/assets/a5b12fb0-2590-4247-8216-562b061fb161" />
<img width="1053" height="264" alt="image" src="https://github.com/user-attachments/assets/e50def32-ae63-414a-8aa7-4f6859aa7254" />
<img width="265" height="71" alt="image" src="https://github.com/user-attachments/assets/1c5bc8ca-1918-49e0-b2dd-6b59796e3b2a" />
<img width="830" height="225" alt="image" src="https://github.com/user-attachments/assets/31a01f35-be6b-408e-9155-e561550faa29" />
**INGRESS RULE..**
<img width="1272" height="385" alt="image" src="https://github.com/user-attachments/assets/fd263755-1b18-455a-a314-3b0c4ccdcee6" />
**EGRESS RULE..**
<img width="1275" height="322" alt="image" src="https://github.com/user-attachments/assets/2f75b4ad-1780-4126-89d3-6d6bb5376ff0" />

<img width="1264" height="505" alt="image" src="https://github.com/user-attachments/assets/e0d09395-5310-4406-86f3-ac443d697256" />
<img width="1302" height="532" alt="image" src="https://github.com/user-attachments/assets/70d6d91e-f0f9-4145-9d60-08a8abce331a" />
<img width="211" height="74" alt="image" src="https://github.com/user-attachments/assets/93952cf5-e8b6-41e6-b1cd-48440a2ce3a6" />
<img width="1231" height="251" alt="image" src="https://github.com/user-attachments/assets/be0e8b5c-43bf-418e-b9a3-6c85089d5ddf" />
<img width="233" height="76" alt="image" src="https://github.com/user-attachments/assets/0178cdf5-12bb-4cff-838c-36c68c61da02" />
<img width="1295" height="461" alt="image" src="https://github.com/user-attachments/assets/81706395-3807-4719-9968-4dc510dfdd83" />

**REMOVING DEFAULT SL...**
<img width="582" height="218" alt="image" src="https://github.com/user-attachments/assets/1248821d-6f39-49df-b0cc-551c9ebc3dfb" />
<img width="1276" height="524" alt="image" src="https://github.com/user-attachments/assets/28ddff92-a373-40d1-999f-5c20575ec674" />

## Now, We are Creating Route Table, add Route Rules, and attaching Route Table.

**Firstly Adding Route Rule for DRG to Public Subnet of hub_vcn_manually...**

<img width="745" height="436" alt="image" src="https://github.com/user-attachments/assets/ad8e4dbc-39c4-4be1-ab6a-b52c3b546be8" />
<img width="1290" height="540" alt="image" src="https://github.com/user-attachments/assets/a296d5dc-84d9-4376-acfd-a9c0a38d2a8b" />
<img width="153" height="69" alt="image" src="https://github.com/user-attachments/assets/9e6907ab-b63f-4cfb-b2ac-3846d4e0d6d6" />
**Adding DRG Gateway..**
<img width="1210" height="503" alt="image" src="https://github.com/user-attachments/assets/0d7ee049-fa51-46b2-9333-231a86be22d1" />
<img width="1249" height="248" alt="image" src="https://github.com/user-attachments/assets/28a03346-82f0-431e-95a4-12bcfa109363" />
<img width="233" height="62" alt="image" src="https://github.com/user-attachments/assets/b54f1cd9-0d14-4f26-a289-532821becfda" />
<img width="1271" height="390" alt="image" src="https://github.com/user-attachments/assets/9f478637-08ab-4f2a-81c0-7e34cbae4560" />
<img width="1310" height="549" alt="image" src="https://github.com/user-attachments/assets/8a54289c-d346-4df2-8c74-11acf8c5c5cd" />
<img width="502" height="51" alt="image" src="https://github.com/user-attachments/assets/1f42dfd8-3c80-43f0-b790-0bc65e743c31" />

**Now, secondly Adding Route Rule for DRG to Private Subnet of spoke_vcn_manually...**

<img width="1287" height="535" alt="image" src="https://github.com/user-attachments/assets/eb7cd3b9-9954-458f-9d84-a867d1d228e2" />
<img width="208" height="58" alt="image" src="https://github.com/user-attachments/assets/903d9223-c643-4d51-97d3-5d41c86455d1" />
<img width="1143" height="364" alt="image" src="https://github.com/user-attachments/assets/a6a2fb90-7a49-4def-ba9f-937622d56997" />
<img width="161" height="69" alt="image" src="https://github.com/user-attachments/assets/d4860d24-384c-4d2b-a9a9-7eb137321e75" />
<img width="1265" height="493" alt="image" src="https://github.com/user-attachments/assets/c826dd0e-42f7-4d70-99bb-e187adce9a84" />
<img width="163" height="77" alt="image" src="https://github.com/user-attachments/assets/9ddf0abf-6f13-4149-a191-ef395259b6ae" />
**Adding DRG Gateway..**
<img width="1215" height="542" alt="image" src="https://github.com/user-attachments/assets/51ecec76-34de-4ff8-9bb3-dea6369fda72" />
<img width="1284" height="257" alt="image" src="https://github.com/user-attachments/assets/b7718dd2-4701-445a-b994-2c80a03ed435" />
<img width="234" height="57" alt="image" src="https://github.com/user-attachments/assets/a5913716-3f34-4552-a31a-821e1c1dffb5" />
<img width="1298" height="549" alt="image" src="https://github.com/user-attachments/assets/d6eaacaa-9e3d-4a6a-a71f-bbe2a0905d18" />
<img width="1284" height="273" alt="image" src="https://github.com/user-attachments/assets/ed429731-19bf-4739-917c-7571d57e206c" />
<img width="262" height="254" alt="image" src="https://github.com/user-attachments/assets/58122e7e-5818-4e1f-8c26-4deeed4c2c81" />
<img width="1047" height="518" alt="image" src="https://github.com/user-attachments/assets/b301299c-8f28-41bd-a902-e25cfeb1e1da" />
<img width="471" height="66" alt="image" src="https://github.com/user-attachments/assets/9bd5a18f-0e7c-4310-ba5d-c268ef66f500" />

# THANKYOU!





















