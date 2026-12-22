<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

import PlaceCard from './components/PlaceCard.vue'

const heroImage =
  'https://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Sunrise_Doi_Samer_Dao_Sri_Nan_National_Park.jpg/1280px-Sunrise_Doi_Samer_Dao_Sri_Nan_National_Park.jpg'

const featuredImage =
  'https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/Doi_Phu_Kha_mountains.jpg/1280px-Doi_Phu_Kha_mountains.jpg'

const muralImage =
  'https://upload.wikimedia.org/wikipedia/commons/d/d7/Nanwatphumin0005k.jpg'

const categories = [
  { id: 'all', label: 'ทั้งหมด' },
  { id: 'nature', label: 'ธรรมชาติและภูเขา' },
  { id: 'temple', label: 'วัดและวัฒนธรรม' },
  { id: 'community', label: 'วิถีชุมชนและพิพิธภัณฑ์' },
]

const places = [
  {
    id: 'wat-phumin',
    name: 'วัดภูมินทร์',
    nameEn: 'Wat Phumin',
    category: 'temple',
    categoryLabel: 'วัดและวัฒนธรรม',
    district: 'อ.เมืองน่าน',
    badge: 'ไฮไลท์เมืองน่าน',
    hours: '06:00 – 18:00 น.',
    fee: 'เข้าชมฟรี',
    bestTime: 'เที่ยวได้ตลอดปี',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/9/98/2013_Wat_Phumin_Nan.jpg/1280px-2013_Wat_Phumin_Nan.jpg',
    credit: 'Takeaway / CC BY-SA 3.0',
    shortDesc:
      'พระอุโบสถทรงจตุรมุขหนึ่งเดียวในไทย ที่ประดิษฐานพระพุทธรูป 4 องค์หันออก 4 ทิศ พร้อมจิตรกรรมฝาผนังไทลื้ออันเลื่องชื่อ',
    fullDesc:
      'วัดภูมินทร์เป็นวัดหลวงเก่าแก่ใจกลางเมืองน่าน สร้างขึ้นราว พ.ศ. 2139 (สมัยเจ้าเจตบุตรพรหมมินทร์) จุดเด่นคือพระอุโบสถและพระวิหารรวมเป็นอาคารทรงจตุรมุขหลังเดียวกันตั้งอยู่บนพญานาคสองตัว และมีภาพจิตรกรรมฝาผนังสมัยปลายคริสต์ศตวรรษที่ 19 ผลงานของหนานบัวผัน ซึ่งรวมถึงภาพ “ปู่ม่านย่าม่าน” หรือกระซิบรักบันลือโลกอันเป็นสัญลักษณ์ของจังหวัดน่าน',
    highlights: [
      'พระอุโบสถทรงจตุรมุขและพญานาคสะดุ้งขนาดใหญ่',
      'พระประธานจตุรพักตร์ 4 องค์ หันพระพักตร์ออกทั้ง 4 ทิศ',
      'จิตรกรรมฝาผนังไทลื้อและภาพ “กระซิบรักบันลือโลก”',
      'อยู่ใกล้ข่วงเมืองน่านและถนนคนเดินกาดข่วงเมืองน่าน',
    ],
    tips: 'แนะนำให้มาช่วงเช้า 07:30–09:00 น. แสงสวยและคนไม่หนาแน่น หรือช่วงเย็นวันศุกร์–อาทิตย์เพื่อเดินต่อที่ถนนคนเดินกาดข่วงเมืองน่าน',
  },
  {
    id: 'doi-samer-dao',
    name: 'ดอยเสมอดาว',
    nameEn: 'Doi Samer Dao',
    category: 'nature',
    categoryLabel: 'ธรรมชาติและภูเขา',
    district: 'อ.นาน้อย',
    badge: 'ยอดนิยมฤดูหนาว',
    hours: 'เปิดตลอดวัน (ติดต่ออุทยานฯ)',
    fee: 'ค่าเข้าอุทยานฯ ชาวไทย ~20 บาท',
    bestTime: 'พ.ย. – ก.พ.',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/6/6c/Morning_sea_of_mist%2C_Doi_Samer_Dao%2C_Si_Nan%2C_Nan%2C_Thailand.jpg/1280px-Morning_sea_of_mist%2C_Doi_Samer_Dao%2C_Si_Nan%2C_Nan%2C_Thailand.jpg',
    credit: 'Kris4to / CC BY-SA 4.0',
    shortDesc:
      'จุดชมทะเลหมอก พระอาทิตย์ขึ้น–ตก และดูดาวยามค่ำคืนแบบ 360 องศา บนสันเขาในอุทยานแห่งชาติศรีน่าน',
    fullDesc:
      'ดอยเสมอดาวตั้งอยู่ในเขตอุทยานแห่งชาติศรีน่าน เป็นพื้นที่ลานกว้างตามสันเขาที่เหมาะแก่การกางเต็นท์พักแรมมากที่สุดแห่งหนึ่งของภาคเหนือ ยามเช้าสามารถชมทะเลหมอกหนานุ่มคลอเคลียแนวเทือกเขาและแม่น้ำน่าน ส่วนยามค่ำคืนท้องฟ้ามืดสนิทมองเห็นทางช้างเผือกและหมู่ดาวได้ชัดเจน ใกล้กันยังมีจุดชมวิวผาหัวสิงห์ให้เดินชมวิวเพิ่มเติม',
    highlights: [
      'ทะเลหมอกยามเช้าและแสงพระอาทิตย์ขึ้นสุดขอบฟ้า',
      'ลานกางเต็นท์พร้อมวิวภูเขาสลับซับซ้อนแบบพาโนรามา',
      'จุดชมดาวและทางช้างเผือกยอดนิยมในฤดูหนาว',
      'อยู่ใกล้ผาหัวสิงห์และเสาดินนาน้อย',
    ],
    tips: 'ช่วงไฮซีซันควรจองพื้นที่กางเต็นท์ล่วงหน้าผ่านระบบอุทยานแห่งชาติ และเตรียมเสื้อกันหนาวเพราะอุณหภูมิกลางคืนอาจลดต่ำกว่า 12°C',
  },
  {
    id: 'bo-kluea',
    name: 'บ่อเกลือโบราณ',
    nameEn: 'Bo Kluea Ancient Salt Wells',
    category: 'community',
    categoryLabel: 'วิถีชุมชนและพิพิธภัณฑ์',
    district: 'อ.บ่อเกลือ',
    badge: 'มรดกกว่า 800 ปี',
    hours: '07:00 – 17:00 น.',
    fee: 'เข้าชมฟรี',
    bestTime: 'พ.ย. – พ.ค.',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Bo_Kluea_01.jpg/1280px-Bo_Kluea_01.jpg',
    credit: 'Takeaway / CC BY-SA 3.0',
    shortDesc:
      'แหล่งต้มเกลือสินเธาว์ภูเขาโบราณกลางหุบเขา สืบทอดภูมิปัญญาการต้มเกลือด้วยเตาฟืนมายาวนานหลายร้อยปี',
    fullDesc:
      'อำเภอบ่อเกลือเป็นชุมชนเล็ก ๆ ในหุบเขาที่โอบล้อมด้วยลำน้ำและขุนเขา มีชื่อเสียงระดับโลกด้านการผลิตเกลือภูเขาหรือ “เกลือสินเธาว์” จากบ่อน้ำเกลือธรรมชาติกลางป่า ชาวบ้านยังคงใช้วิธีดั้งเดิมในการตักน้ำเกลือมาต้มในกระทะเหล็กขนาดใหญ่บนเตาฟืน จนได้เกลือขาวสะอาดเป็นของฝากขึ้นชื่อของจังหวัดน่าน',
    highlights: [
      'ชมกระบวนการต้มเกลือภูเขาแบบดั้งเดิมบนเตาฟืน',
      'เลือกซื้อดอกเกลือและผลิตภัณฑ์สปาจากเกลือสินเธาว์',
      'เดินเล่นหมู่บ้านไม้ริมลำน้ำมางท่ามกลางอากาศเย็นสบาย',
      'เป็นเส้นทางต่อเนื่องไปยังหมู่บ้านสะปันและน้ำตกสะปัน',
    ],
    tips: 'ช่วงเช้าอากาศเย็นจะเห็นไอน้ำลอยจากโรงต้มเกลือสวยมาก และมีร้านกาแฟเล็ก ๆ ริมลำธารให้นั่งพักระหว่างทาง',
  },
  {
    id: 'doi-phu-kha',
    name: 'อุทยานแห่งชาติดอยภูคา',
    nameEn: 'Doi Phu Kha National Park',
    category: 'nature',
    categoryLabel: 'ธรรมชาติและภูเขา',
    district: 'อ.ปัว – อ.บ่อเกลือ',
    badge: 'แนะนำประจำฤดูกาล',
    hours: '06:00 – 18:00 น.',
    fee: 'ค่าเข้าอุทยานฯ ชาวไทย ~40 บาท',
    bestTime: 'ก.พ. – มี.ค. (ชมพูภูคา)',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Doi_Pu_Kha_top.jpg/1280px-Doi_Pu_Kha_top.jpg',
    credit: 'Takeaway / CC BY-SA 3.0',
    shortDesc:
      'ขุนเขาสูงตระหง่านเหนือทะเลหมอก แหล่งพรรณไม้หายาก “ดอกชมพูภูคา” และเส้นทางลอยฟ้า 1256 สุดอลังการ',
    fullDesc:
      'อุทยานแห่งชาติดอยภูคาครอบคลุมพื้นที่ป่าดิบเขาอันอุดมสมบูรณ์ทางตอนเหนือของน่าน มียอดดอยสูงสุดถึง 1,980 เมตร เป็นถิ่นกำเนิดของต้นชมพูภูคา (Bretschneidera sinensis) ไม้ยืนต้นหายากที่ออกดอกสีชมพูสะพรั่งราวเดือนกุมภาพันธ์–มีนาคม รวมถึงต้นเต่าร้างยักษ์ และจุดชมวิว 1,715 บนถนนลอยฟ้าหมายเลข 1256',
    highlights: [
      'จุดชมวิว 1,715 มองเห็นแนวทิวเขาสลับซับซ้อนสุดสายตา',
      'ดอกชมพูภูคาสีชมพูอ่อนที่บานปีละหนึ่งครั้ง',
      'ป่าเต่าร้างยักษ์และเส้นทางเดินศึกษาธรรมชาติ',
      'ขับรถชมวิวบนทางหลวงหมายเลข 1256 เชื่อมปัว–บ่อเกลือ',
    ],
    tips: 'ถนนขึ้นดอยมีโค้งลาดชันหลายจุด ควรตรวจเช็กระบบเบรกและยางรถยนต์ให้พร้อมก่อนเดินทาง และหลีกเลี่ยงการขับรถตอนกลางคืน',
  },
  {
    id: 'wat-phra-that-chae-haeng',
    name: 'วัดพระธาตุแช่แห้ง',
    nameEn: 'Wat Phra That Chae Haeng',
    category: 'temple',
    categoryLabel: 'วัดและวัฒนธรรม',
    district: 'อ.ภูเพียง',
    badge: 'พระธาตุประจำปีเถาะ',
    hours: '06:00 – 18:00 น.',
    fee: 'เข้าชมฟรี',
    bestTime: 'เที่ยวได้ตลอดปี',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/a/ad/Wat_Phra_That_Chae_Haeng_%E0%B8%A7%E0%B8%B1%E0%B8%94%E0%B8%9E%E0%B8%A3%E0%B8%B0%E0%B8%98%E0%B8%B2%E0%B8%95%E0%B8%B8%E0%B9%81%E0%B8%8A%E0%B9%88%E0%B9%81%E0%B8%AB%E0%B9%89%E0%B8%87.jpg',
    credit: 'Jusung / CC BY-SA 4.0',
    shortDesc:
      'พระอารามหลวงเก่าแก่กว่า 600 ปี องค์พระธาตุสีทองทรงระฆังแบบล้านนา พระธาตุคู่บ้านคู่เมืองและประจำปีเถาะ',
    fullDesc:
      'วัดพระธาตุแช่แห้งตั้งอยู่บนเนินเขาฝั่งตะวันออกของแม่น้ำน่าน ห่างจากตัวเมืองประมาณ 3 กิโลเมตร สร้างขึ้นราว พ.ศ. 1891–1896 องค์พระธาตุเจดีย์บุทองจังโกสีทองอร่ามสูงราว 55.5 เมตร ศิลปะล้านนาที่ได้รับอิทธิพลจากสุโขทัย เป็นสถานที่ศักดิ์สิทธิ์คู่บ้านคู่เมืองน่านและเป็นพระธาตุประจำปีเกิดของคนปีเถาะ (กระต่าย)',
    highlights: [
      'องค์พระธาตุสีทองอร่ามสูงกว่า 55 เมตรบนเนินเขา',
      'บันไดพญานาคคู่และซุ้มประตูโขงศิลปะล้านนา',
      'พระวิหารหลวงและงานประเพณีหกเป็งประจำปี',
      'ตั้งอยู่ไม่ไกลจากใจกลางเมืองน่าน เดินทางสะดวก',
    ],
    tips: 'แต่งกายสุภาพก่อนเข้าเขตพระอาราม ช่วงบ่ายแก่ ๆ แสงแดดส่องกระทบองค์เจดีย์สีทองสวยงามเป็นพิเศษ',
  },
  {
    id: 'wat-phra-that-khao-noi',
    name: 'วัดพระธาตุเขาน้อย',
    nameEn: 'Wat Phra That Khao Noi',
    category: 'temple',
    categoryLabel: 'วัดและวัฒนธรรม',
    district: 'อ.เมืองน่าน',
    badge: 'จุดชมวิวเมืองน่าน',
    hours: '06:00 – 18:00 น.',
    fee: 'เข้าชมฟรี',
    bestTime: 'เช้าตรู่ & เย็น',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Wat_Phra_That_Khao_Noi_2.jpg/1280px-Wat_Phra_That_Khao_Noi_2.jpg',
    credit: 'Manoonp / CC BY-SA 4.0',
    shortDesc:
      'วัดบนยอดดอยเขาน้อย โดดเด่นด้วยพระพุทธรูปปางลีลาองค์ใหญ่ที่ทอดสายตามองเห็นทิวทัศน์เมืองน่านทั้งหุบเขา',
    fullDesc:
      'วัดพระธาตุเขาน้อยตั้งอยู่บนยอดดอยเขาน้อยด้านทิศตะวันตกของเมืองน่าน ภายในมีเจดีย์องค์เก่าแก่ศิลปะพม่าผสมล้านนา และลานชมวิวที่ประดิษฐาน “พระพุทธมหาอุตมมงคลนันทบุรีศรีเมืองน่าน” พระพุทธรูปปางลีลาองค์สีทองสูงตระหง่าน จากลานชมวิวนี้สามารถมองเห็นผังเมืองน่าน ทิวเขาโดยรอบ และทะเลหมอกบาง ๆ ในฤดูหนาวได้กว้างไกล',
    highlights: [
      'พระพุทธมหาอุตมมงคลนันทบุรีศรีเมืองน่าน ปางลีลาองค์ใหญ่',
      'จุดชมวิวมุมสูงเห็นตัวเมืองน่านทั้งเมือง',
      'บันไดนาค 303 ขั้นสำหรับผู้ที่ชื่นชอบการเดินออกกำลังกาย',
      'มีถนนลาดยางขับรถขึ้นถึงลานจอดด้านบนได้สะดวก',
    ],
    tips: 'ช่วง 06:00–07:30 น. มีโอกาสเห็นสายหมอกลอยเหนือเมืองน่าน และช่วง 17:00 น. เป็นเวลาชมแสงเย็นที่ดีที่สุด',
  },
  {
    id: 'wat-ming-mueang',
    name: 'วัดมิ่งเมือง',
    nameEn: 'Wat Ming Mueang',
    category: 'temple',
    categoryLabel: 'วัดและวัฒนธรรม',
    district: 'อ.เมืองน่าน',
    badge: 'ศิลปะปูนปั้นสีขาว',
    hours: '06:00 – 18:00 น.',
    fee: 'เข้าชมฟรี',
    bestTime: 'เที่ยวได้ตลอดปี',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/2/26/Wat_Ming_Mueang_Nan_01.jpg/1280px-Wat_Ming_Mueang_Nan_01.jpg',
    credit: 'Takeaway / CC BY-SA 3.0',
    shortDesc:
      'วัดสีขาววิจิตรตระการตาด้วยลวดลายปูนปั้นแบบล้านนา และเป็นที่ประดิษฐานเสาพระหลักเมืองน่าน',
    fullDesc:
      'วัดมิ่งเมืองตั้งอยู่กลางตัวเมืองน่าน ห่างจากวัดภูมินทร์เพียงไม่กี่ร้อยเมตร โดดเด่นด้วยพระอุโบสถสีขาวทั้งหลังที่ประดับลวดลายปูนปั้นวิจิตรงดงามฝีมือสกุลช่างเชียงแสน ภายในวัดยังเป็นที่ตั้งของ “ศาลพระหลักเมืองน่าน” ศูนย์รวมจิตใจชาวเมืองน่านที่นิยมแวะสักการะเพื่อความเป็นสิริมงคลก่อนเริ่มทริป',
    highlights: [
      'พระอุโบสถสีขาวสลักลวดลายปูนปั้นล้านนาสุดประณีต',
      'ศาลพระหลักเมืองน่านอันศักดิ์สิทธิ์คู่เมือง',
      'ภาพจิตรกรรมฝาผนังเล่าเรื่องประวัติศาสตร์เมืองน่าน',
      'เดินเชื่อมต่อไปยังวัดภูมินทร์และพิพิธภัณฑ์ได้ง่าย',
    ],
    tips: 'เหมาะแก่การวางเป็นจุดแรกของการเดินชมวัดในเขตเมืองเก่าน่านเพื่อสักการะเสาหลักเมืองเสริมสิริมงคล',
  },
  {
    id: 'nan-national-museum',
    name: 'พิพิธภัณฑสถานแห่งชาติน่าน',
    nameEn: 'Nan National Museum',
    category: 'community',
    categoryLabel: 'วิถีชุมชนและพิพิธภัณฑ์',
    district: 'อ.เมืองน่าน',
    badge: 'แลนด์มาร์กถ่ายรูป',
    hours: '09:00 – 16:00 น. (ปิดวันจันทร์–อังคาร)',
    fee: 'ชาวไทย 20 บาท',
    bestTime: 'ช่วงเช้าหรือบ่ายต้น',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/Mus%C3%A9e_National_de_Nan.jpg/1280px-Mus%C3%A9e_National_de_Nan.jpg',
    credit: 'Ellnik / CC BY-SA 3.0',
    shortDesc:
      'อดีตหอคำเจ้าผู้ครองนครน่าน จัดแสดงโบราณวัตถุและ “งาช้างดำ” คู่บ้านคู่เมือง พร้อมซุ้มลีลาวดีด้านหน้า',
    fullDesc:
      'พิพิธภัณฑสถานแห่งชาติน่านตั้งอยู่ในอาคารเก่าแก่ทรงยุโรปผสมล้านนาซึ่งเคยเป็น “หอคำ” หรือที่ประทับของเจ้าผู้ครองนครน่าน ภายในจัดแสดงประวัติศาสตร์ชาติพันธุ์ วัฒนธรรมล้านนา–ไทลื้อ เครื่องใช้โบราณ และโบราณวัตถุล้ำค่าอย่าง “งาช้างดำ” ด้านหน้าอาคารยังมีอุโมงค์ต้นลีลาวดีที่โค้งประสานกันอย่างงดงาม',
    highlights: [
      'ชม “งาช้างดำ” โบราณวัตถุสำคัญคู่เมืองน่าน',
      'เรียนรู้เรื่องราวประวัติศาสตร์และชาติพันธุ์ชาวน่าน',
      'สถาปัตยกรรมหอคำเก่าแก่ที่ได้รับการอนุรักษ์อย่างดี',
      'ซุ้มลีลาวดีด้านหน้าพิพิธภัณฑ์ มุมถ่ายรูปยอดนิยม',
    ],
    tips: 'ตรวจสอบวันทำการก่อนเดินทางเนื่องจากพิพิธภัณฑ์ปิดให้บริการวันจันทร์–อังคาร และวันหยุดนักขัตฤกษ์บางวัน',
  },
  {
    id: 'pua-district',
    name: 'อำเภอปัว (ทุ่งนาและขุนเขา)',
    nameEn: 'Pua District',
    category: 'community',
    categoryLabel: 'วิถีชุมชนและพิพิธภัณฑ์',
    district: 'อ.ปัว',
    badge: 'สโลว์ไลฟ์กลางหุบเขา',
    hours: 'เปิดตลอดวัน (ขึ้นกับแต่ละร้าน/วัด)',
    fee: 'ไม่มีค่าเข้าพื้นที่',
    bestTime: 'ส.ค. – ต.ค. (นาเขียวขจี)',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/c/cd/Uan%2C_Pua_District%2C_Nan%2C_Thailand_-_panoramio_-_mohigan_%284%29.jpg/1280px-Uan%2C_Pua_District%2C_Nan%2C_Thailand_-_panoramio_-_mohigan_%284%29.jpg',
    credit: 'mohigan / CC BY-SA 3.0',
    shortDesc:
      'หุบเขาสีเขียวแห่งเมืองปัว โดดเด่นด้วยวิถีไทลื้อ ผ้าทอลายน้ำไหล คาเฟ่ทุ่งนา และประตูสู่ดอยภูคา',
    fullDesc:
      'อำเภอปัวอยู่ห่างจากตัวเมืองน่านราว 60 กิโลเมตร เป็นเมืองเล็ก ๆ ท่ามกลางทุ่งนาและทิวเขาที่ยังคงวิถีชีวิตชาวไทลื้ออย่างเรียบง่าย นักท่องเที่ยวนิยมมาเดินชมงานผ้าทอมือ แวะชิมกาแฟและโกโก้ออร์แกนิกจากไร่ท้องถิ่น ไหว้พระวัดภูเก็ตและวัดต้นแหลง ก่อนเดินทางขึ้นสู่อุทยานแห่งชาติดอยภูคา',
    highlights: [
      'วิวทุ่งนาเขียวขจีตัดกับฉากหลังแนวเขาดอยภูคา',
      'แหล่งผ้าทอไทลื้อและหัตถกรรมพื้นบ้านคุณภาพ',
      'คาเฟ่ท้องถิ่น กาแฟน่าน และฟาร์มโกโก้ออร์แกนิก',
      'จุดพักระหว่างเส้นทางเมืองน่าน – ดอยภูคา – บ่อเกลือ',
    ],
    tips: 'หากต้องการเห็นทุ่งนาสีเขียวสดให้มาช่วงปลายฝน (ส.ค.–ต.ค.) หรือถ้าชอบอากาศหนาวเย็นกับแสงนุ่ม ๆ แนะนำช่วง พ.ย.–ม.ค.',
  },
]

const itineraryDays = [
  {
    id: 'day1',
    label: 'วันที่ 1',
    title: 'เมืองเก่าน่าน & ศิลปวัฒนธรรม',
    subtitle: 'เดินทางสบาย ๆ ภายในตัวเมืองน่าน เก็บครบวัดดัง พิพิธภัณฑ์ และอาหารพื้นเมือง',
    schedule: [
      {
        time: '08:30 น.',
        slot: 'เช้า',
        activity: 'สักการะเสาหลักเมืองที่วัดมิ่งเมือง',
        detail: 'เริ่มต้นทริปด้วยความสิริมงคล ชมลวดลายปูนปั้นสีขาวอันประณีตของพระอุโบสถ',
      },
      {
        time: '09:30 น.',
        slot: 'สาย',
        activity: 'วัดภูมินทร์ & พิพิธภัณฑสถานแห่งชาติน่าน',
        detail: 'เดินชมภาพจิตรกรรมฝาผนัง แวะถ่ายรูปซุ้มลีลาวดี และเรียนรู้ประวัติศาสตร์เมืองน่าน',
      },
      {
        time: '12:30 น.',
        slot: 'กลางวัน',
        activity: 'ชิมข้าวซอยน่านและขนมจีนน้ำเงี้ยว',
        detail: 'พักเติมพลังที่ร้านอาหารพื้นเมืองรอบข่วงเมืองน่าน พร้อมกาแฟดริปจากดอย',
      },
      {
        time: '15:00 น.',
        slot: 'บ่าย',
        activity: 'ไหว้พระธาตุแช่แห้ง & ชมวิววัดพระธาตุเขาน้อย',
        detail: 'ปิดท้ายช่วงเย็นด้วยวิวเมืองน่านจากยอดดอยเขาน้อยยามพระอาทิตย์ตกดิน',
      },
    ],
  },
  {
    id: 'day2',
    label: 'วันที่ 2',
    title: 'ปัว – ดอยภูคา – บ่อเกลือ',
    subtitle: 'เส้นทางขุนเขาและวิถีชุมชนทางตอนเหนือ สูดอากาศบริสุทธิ์ตลอดทั้งวัน',
    schedule: [
      {
        time: '07:30 น.',
        slot: 'เช้า',
        activity: 'ออกเดินทางสู่ อ.ปัว',
        detail: 'แวะชมทุ่งนา จิบกาแฟยามเช้า และเลือกซื้อผ้าทอไทลื้อเป็นของฝาก',
      },
      {
        time: '10:30 น.',
        slot: 'สาย',
        activity: 'ขับรถขึ้นทางหลวง 1256 สู่ดอยภูคา',
        detail: 'แวะจุดชมวิว 1,715 ชมป่าเต่าร้างยักษ์ และเดินเล่นจุดชมดอกชมพูภูคา (ช่วง ก.พ.–มี.ค.)',
      },
      {
        time: '13:30 น.',
        slot: 'กลางวัน',
        activity: 'ถึงชุมชนบ่อเกลือโบราณ',
        detail: 'รับประทานอาหารกลางวันริมลำน้ำ และชมการต้มเกลือสินเธาว์บนเตาฟืนแบบดั้งเดิม',
      },
      {
        time: '16:30 น.',
        slot: 'เย็น',
        activity: 'พักผ่อนท่ามกลางหุบเขาและเสียงลำธาร',
        detail: 'ดื่มด่ำอากาศเย็นสบายยามค่ำคืน ชิมอาหารเหนือและผักพื้นบ้านสดใหม่',
      },
    ],
  },
  {
    id: 'day3',
    label: 'วันที่ 3',
    title: 'ดอยเสมอดาว & ชมทะเลหมอก',
    subtitle: 'เก็บโมเมนต์ธรรมชาติสุดประทับใจก่อนเดินทางกลับพร้อมความทรงจำดี ๆ',
    schedule: [
      {
        time: '06:00 น.',
        slot: 'เช้าตรู่',
        activity: 'ชมพระอาทิตย์ขึ้นและทะเลหมอกดอยเสมอดาว',
        detail: 'ตื่นรับลมหนาวบนสันเขาอุทยานแห่งชาติศรีน่าน จิบเครื่องดื่มร้อน ๆ ท่ามกลางสายหมอก',
      },
      {
        time: '08:30 น.',
        slot: 'เช้า',
        activity: 'เดินเล่นจุดชมวิวผาหัวสิงห์',
        detail: 'มองเห็นโค้งแม่น้ำน่านและป่าเขากว้างไกลก่อนเก็บเต็นท์ลงจากดอย',
      },
      {
        time: '12:00 น.',
        slot: 'กลางวัน',
        activity: 'แวะซื้อของฝากประจำจังหวัด',
        detail: 'เลือกเกลือภูเขา มะแขว่น น้ำพริกพื้นเมือง และเมล็ดกาแฟคั่วสดจากน่าน',
      },
      {
        time: '15:00 น.',
        slot: 'บ่าย',
        activity: 'เดินทางกลับโดยสวัสดิภาพ',
        detail: 'กลับสู่ตัวเมืองน่านเพื่อขึ้นเครื่องบินหรือรถโดยสารกลับกรุงเทพฯ',
      },
    ],
  },
]

const localFoods = [
  {
    tag: 'เมนูจานเด็ด',
    name: 'ข้าวซอยน่าน',
    desc: 'เส้นบะหมี่เหนียวนุ่มในน้ำแกงกะทิหอมเครื่องแกงอ่อน ๆ เสิร์ฟพร้อมผักกาดดอง หอมแดง และพริกผัดน้ำมัน',
    accent: 'gold',
  },
  {
    tag: 'เครื่องเทศขึ้นชื่อ',
    name: 'ไก่ทอดมะแขว่น & น้ำพริกมะแขว่น',
    desc: 'เอกลักษณ์เฉพาะถิ่นของน่าน กลิ่นหอมซ่าปลายลิ้นจาก “มะแขว่น” พืชสมุนไพรพื้นบ้านบนภูเขา',
    accent: 'terracotta',
  },
  {
    tag: 'อาหารเหนือแท้',
    name: 'ขนมจีนน้ำเงี้ยวน่าน',
    desc: 'น้ำซุปรสกลมกล่อมสีแดงจากมะเขือส้ม ดอกงิ้ว และถั่วเน่า เสิร์ฟคู่แคบหมูกรอบและผักสด',
    accent: 'green',
  },
  {
    tag: 'ของฝากทรงคุณค่า',
    name: 'เกลือสินเธาว์บ่อเกลือ',
    desc: 'เกลือภูเขาบริสุทธิ์ไม่มีไอโอดีนตามธรรมชาติ เหมาะสำหรับปรุงอาหาร ดองผัก และทำผลิตภัณฑ์ดูแลผิว',
    accent: 'gold',
  },
  {
    tag: 'คาเฟ่และเครื่องดื่ม',
    name: 'กาแฟน่าน & โกโก้อำเภอปัว',
    desc: 'เมล็ดกาแฟอาราบิก้าปลูกบนดอยสูงและโกโก้คราฟต์ที่ผ่านการคั่วและบ่มจากไร่เกษตรกรท้องถิ่น',
    accent: 'terracotta',
  },
  {
    tag: 'หัตถกรรมล้านนา',
    name: 'ผ้าทอไทลื้อ ลายน้ำไหล',
    desc: 'ผืนผ้าทอมือสีสันสดใส ลวดลายพริ้วไหวดั่งสายน้ำ สะท้อนเรื่องราวและภูมิปัญญาชาวไทลื้อเมืองน่าน',
    accent: 'green',
  },
]

const seasons = [
  {
    season: 'ฤดูหนาว (ไฮซีซัน)',
    months: 'พฤศจิกายน – กุมภาพันธ์',
    temp: '10°C – 26°C',
    badge: 'แนะนำที่สุด',
    desc: 'อากาศเย็นสบาย ทะเลหมอกหนาแน่นบนดอยเสมอดาวและดอยภูคา เหมาะแก่การกางเต็นท์ ดูดาว และชมดอกชมพูภูคาช่วงปลายฤดู',
  },
  {
    season: 'ฤดูฝน (กรีนซีซัน)',
    months: 'กรกฎาคม – ตุลาคม',
    temp: '22°C – 30°C',
    badge: 'เขียวขจี & สงบ',
    desc: 'ทุ่งนาเมืองปัวและขุนเขาปกคลุมด้วยสีเขียวสด นักท่องเที่ยวน้อย ค่าที่พักย่อมเยา แต่ควรระวังถนนลื่นบนเส้นทางภูเขา',
  },
  {
    season: 'ฤดูร้อน',
    months: 'มีนาคม – มิถุนายน',
    temp: '24°C – 37°C',
    badge: 'เที่ยววัด & เมืองเก่า',
    desc: 'เหมาะแก่การเที่ยววัดในเมืองเก่า พิพิธภัณฑ์ และคาเฟ่ติดแอร์ รวมถึงสัมผัสงานประเพณีสงกรานต์ล้านนาของชาวน่าน',
  },
]

const transportOptions = [
  {
    title: 'เครื่องบิน',
    meta: 'ใช้เวลา ~1 ชม. 15 นาที',
    desc: 'มีเที่ยวบินตรงจากกรุงเทพฯ (ดอนเมือง/สุวรรณภูมิ) ลงที่ท่าอากาศยานน่านนคร ห่างจากใจกลางเมืองเพียง 4 กม.',
  },
  {
    title: 'รถทัวร์โดยสาร',
    meta: 'ใช้เวลา ~9 – 10 ชม.',
    desc: 'ขึ้นรถจากสถานีขนส่งหมอชิต 2 ถึง บขส. น่าน มีรอบกลางคืนให้นอนพักและถึงเมืองน่านในตอนเช้าพอดี',
  },
  {
    title: 'ขับรถยนต์ส่วนตัว',
    meta: 'ระยะทาง ~670 กม. จาก กทม.',
    desc: 'ขับผ่านนครสวรรค์–พิษณุโลก–แพร่–น่าน สะดวกที่สุดหากต้องการขับเที่ยวครบทั้งปัว ดอยภูคา และบ่อเกลือ',
  },
  {
    title: 'การเดินทางในจังหวัด',
    meta: 'เช่ารถ / มอเตอร์ไซค์ / สองแถว',
    desc: 'ในตัวเมืองปั่นจักรยานหรือเดินเที่ยวได้รอบ ส่วนเส้นทางขึ้นดอยแนะนำเช่ารถยนต์ที่สภาพเครื่องและเบรกสมบูรณ์',
  },
]

const gallery = [
  {
    id: 'gal-1',
    title: 'ทะเลหมอกและแสงแรกแห่งดอยเสมอดาว',
    subtitle: 'อุทยานแห่งชาติศรีน่าน อ.นาน้อย',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Sunrise_Doi_Samer_Dao_Sri_Nan_National_Park.jpg/1280px-Sunrise_Doi_Samer_Dao_Sri_Nan_National_Park.jpg',
    credit: 'BerryJ / CC BY-SA 4.0',
    span: 'wide',
  },
  {
    id: 'gal-2',
    title: 'ค่ำคืนแห่งดวงดาวและต้นไม้คู่',
    subtitle: 'ดอยเสมอดาว อุทยานแห่งชาติศรีน่าน',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/a/af/Night_scene_Duo_tree_Doi_Samer_Dao_Sri_Nan_National_Park.jpg/1280px-Night_scene_Duo_tree_Doi_Samer_Dao_Sri_Nan_National_Park.jpg',
    credit: 'BerryJ / CC BY-SA 4.0',
    span: 'normal',
  },
  {
    id: 'gal-3',
    title: 'ด้านหน้าพระอุโบสถวัดภูมินทร์',
    subtitle: 'ใจกลางเมืองน่าน อ.เมืองน่าน',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/Wat_Phumin_devant%2C_Nan.jpg/1280px-Wat_Phumin_devant%2C_Nan.jpg',
    credit: 'Ellnik / CC BY-SA 1.0',
    span: 'normal',
  },
  {
    id: 'gal-4',
    title: 'วิวตัวเมืองน่านจากวัดพระธาตุเขาน้อย',
    subtitle: 'ดอยเขาน้อย อ.เมืองน่าน',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/Wat_Phra_That_Khao_Noi.jpg/1280px-Wat_Phra_That_Khao_Noi.jpg',
    credit: 'K.Phothiwijit / CC BY-SA 3.0',
    span: 'normal',
  },
  {
    id: 'gal-5',
    title: 'ลานกางเต็นท์ดอยเสมอดาว',
    subtitle: 'บรรยากาศพักแรมท่ามกลางขุนเขา',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/thumb/4/43/1104_Camp_site_on_Doy_Samur_Dow_-_Si_Nan_National_Park%2C_Nan%2C_Thailand.jpg/1280px-1104_Camp_site_on_Doy_Samur_Dow_-_Si_Nan_National_Park%2C_Nan%2C_Thailand.jpg',
    credit: 'Piith.hant / CC BY-SA 4.0',
    span: 'normal',
  },
  {
    id: 'gal-6',
    title: 'เส้นทางภูเขาสู่อุทยานแห่งชาติดอยภูคา',
    subtitle: 'ทางหลวงหมายเลข 1256 เชื่อม อ.ปัว – อ.บ่อเกลือ',
    image:
      'https://upload.wikimedia.org/wikipedia/commons/3/34/Nan_z_doi_phuka_2006_1003.jpg',
    credit: 'Takeaway / CC BY-SA 3.0',
    span: 'wide',
  },
]

const faqs = [
  {
    q: 'เที่ยวจังหวัดน่านควรไปเดือนไหนดีที่สุด?',
    a: 'ช่วงพฤศจิกายน–กุมภาพันธ์เป็นฤดูท่องเที่ยวที่ได้รับความนิยมที่สุด เพราะอากาศเย็นสบาย มีทะเลหมอกหนาบนดอยเสมอดาวและดอยภูคา ส่วนเดือนสิงหาคม–ตุลาคมจะเหมาะสำหรับคนชอบทุ่งนาเขียวขจีที่ อ.ปัว และบรรยากาศเงียบสงบ',
  },
  {
    q: 'ไม่มีรถส่วนตัวสามารถเที่ยวน่านได้หรือไม่?',
    a: 'ได้แน่นอน ในเขตเมืองเก่าน่านสามารถเดินหรือปั่นจักรยานเที่ยววัดภูมินทร์ วัดมิ่งเมือง พิพิธภัณฑสถานแห่งชาติน่าน และกาดข่วงเมืองน่านได้ครบ ส่วนการไปปัว บ่อเกลือ หรือดอยเสมอดาว สามารถซื้อแพ็กเกจรถพร้อมคนขับท้องถิ่น หรือใช้บริการรถสองแถว/รถตู้สายเมืองน่าน–ปัวได้',
  },
  {
    q: 'กางเต็นท์ที่ดอยเสมอดาวต้องจองล่วงหน้าไหม?',
    a: 'ช่วงวันหยุดยาวและฤดูหนาว (พ.ย.–ม.ค.) นักท่องเที่ยวจำนวนมาก แนะนำให้ตรวจสอบและจองพื้นที่ล่วงหน้าผ่านระบบจองของกรมอุทยานแห่งชาติฯ เพื่อความแน่นอน และควรพกเสื้อกันหนาวกับไฟฉายติดตัวไปด้วย',
  },
  {
    q: 'ดอกชมพูภูคาบานช่วงไหน?',
    a: 'ดอกชมพูภูคาเป็นพันธุ์ไม้หายากของอุทยานแห่งชาติดอยภูคา โดยทั่วไปจะเริ่มบานช่วงกลางเดือนกุมภาพันธ์ถึงต้นเดือนมีนาคม ทั้งนี้ขึ้นอยู่กับสภาพอากาศในแต่ละปี ควรตรวจสอบข้อมูลกับทางอุทยานฯ ก่อนเดินทาง',
  },
]

const activeCategory = ref('all')
const searchQuery = ref('')
const activeDayId = ref('day1')
const selectedPlace = ref(null)
const lightboxIndex = ref(-1)
const openFaqIndex = ref(0)
const failedImages = ref({})
const mobileMenuOpen = ref(false)

const filteredPlaces = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  return places.filter((place) => {
    const matchCategory = activeCategory.value === 'all' || place.category === activeCategory.value
    const matchQuery =
      !q ||
      place.name.toLowerCase().includes(q) ||
      place.nameEn.toLowerCase().includes(q) ||
      place.district.toLowerCase().includes(q) ||
      place.shortDesc.toLowerCase().includes(q) ||
      place.categoryLabel.toLowerCase().includes(q)
    return matchCategory && matchQuery
  })
})

const currentDay = computed(
  () => itineraryDays.find((day) => day.id === activeDayId.value) ?? itineraryDays[0],
)

const currentLightboxPhoto = computed(() =>
  lightboxIndex.value >= 0 ? gallery[lightboxIndex.value] : null,
)

function markImageFailed(key) {
  failedImages.value = { ...failedImages.value, [key]: true }
}

function openPlaceDetail(place) {
  selectedPlace.value = place
  document.body.style.overflow = 'hidden'
}

function closePlaceDetail() {
  selectedPlace.value = null
  if (lightboxIndex.value < 0) {
    document.body.style.overflow = ''
  }
}

function openLightbox(index) {
  lightboxIndex.value = index
  document.body.style.overflow = 'hidden'
}

function closeLightbox() {
  lightboxIndex.value = -1
  if (!selectedPlace.value) {
    document.body.style.overflow = ''
  }
}

function stepLightbox(direction) {
  const total = gallery.length
  lightboxIndex.value = (lightboxIndex.value + direction + total) % total
}

function toggleFaq(index) {
  openFaqIndex.value = openFaqIndex.value === index ? -1 : index
}

function resetFilters() {
  activeCategory.value = 'all'
  searchQuery.value = ''
}

function handleKeydown(event) {
  if (event.key === 'Escape') {
    if (lightboxIndex.value >= 0) {
      closeLightbox()
    } else if (selectedPlace.value) {
      closePlaceDetail()
    }
  } else if (lightboxIndex.value >= 0 && event.key === 'ArrowRight') {
    stepLightbox(1)
  } else if (lightboxIndex.value >= 0 && event.key === 'ArrowLeft') {
    stepLightbox(-1)
  }
}

onMounted(() => {
  document.title = 'ที่เที่ยวในจังหวัดน่าน — คู่มือท่องเที่ยวเมืองน่าน'
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
})
</script>

<template>
  <div class="nan-page">
    <!-- Sticky Navigation -->
    <header class="site-header">
      <div class="container nav-inner">
        <a href="#top" class="brand" @click="mobileMenuOpen = false">
          <span class="brand-mark" aria-hidden="true">น่าน</span>
          <span class="brand-text">
            <strong>เที่ยวจังหวัดน่าน</strong>
            <small>Nan Travel Guide</small>
          </span>
        </a>

        <button
          type="button"
          class="menu-toggle"
          :aria-expanded="mobileMenuOpen"
          aria-label="เปิดหรือปิดเมนูนำทาง"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>

        <nav class="main-nav" :class="{ open: mobileMenuOpen }" aria-label="เมนูหลัก">
          <a href="#places" @click="mobileMenuOpen = false">สถานที่เที่ยว</a>
          <a href="#culture" @click="mobileMenuOpen = false">วัฒนธรรม</a>
          <a href="#itinerary" @click="mobileMenuOpen = false">แพลน 3 วัน</a>
          <a href="#food" @click="mobileMenuOpen = false">ของกิน&amp;ของฝาก</a>
          <a href="#guide" @click="mobileMenuOpen = false">คู่มือเดินทาง</a>
          <a href="#gallery" @click="mobileMenuOpen = false">แกลเลอรี</a>
        </nav>
      </div>
    </header>

    <main id="top">
      <!-- Hero Banner -->
      <section class="hero" aria-label="แนะนำจังหวัดน่าน">
        <img
          v-if="!failedImages.hero"
          :src="heroImage"
          alt="พระอาทิตย์ขึ้นเหนือทะเลหมอกที่ดอยเสมอดาว จังหวัดน่าน"
          class="hero-bg"
          @error="markImageFailed('hero')"
        />
        <div class="hero-overlay"></div>

        <div class="container hero-content">
          <p class="hero-eyebrow">เสน่ห์เมืองน่าน · เหนือสุดแห่งความสงบ</p>
          <h1 class="hero-title">ที่เที่ยวในจังหวัดน่าน</h1>
          <p class="hero-subtitle">
            ออกเดินทางสัมผัสขุนเขา ทะเลหมอกยามเช้า ศิลปวัฒนธรรมไทลื้อกว่า 600 ปี
            บ่อเกลือโบราณกลางหุบเขา และวิถีสโลว์ไลฟ์อันแสนอบอุ่น
          </p>

          <div class="hero-actions">
            <a href="#places" class="btn btn-gold">สำรวจ 9 ที่เที่ยวยอดนิยม</a>
            <a href="#itinerary" class="btn btn-outline">ดูแพลน 3 วัน 2 คืน</a>
          </div>

          <p class="author-badge">จัดทำโดย ชื่อ-นามสกุล</p>
        </div>

        <div class="hero-stats-wrap">
          <div class="container">
            <div class="stats-grid">
              <div class="stat-item">
                <strong>9 แห่ง</strong>
                <span>สถานที่ท่องเที่ยวคัดสรร</span>
              </div>
              <div class="stat-item">
                <strong>15 อำเภอ</strong>
                <span>ทั่วหุบเขาเมืองน่าน</span>
              </div>
              <div class="stat-item">
                <strong>1,980 ม.</strong>
                <span>ความสูงยอดดอยภูคา</span>
              </div>
              <div class="stat-item">
                <strong>600+ ปี</strong>
                <span>ประวัติศาสตร์ล้านนา–ไทลื้อ</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Seasonal Recommendation Spotlight (Doi Phu Kha) -->
      <section class="section spotlight-section">
        <div class="container">
          <div class="spotlight-card">
            <div class="spotlight-media">
              <img
                v-if="!failedImages.featured"
                :src="featuredImage"
                alt="ทิวเขาอุทยานแห่งชาติดอยภูคา จังหวัดน่าน"
                loading="lazy"
                @error="markImageFailed('featured')"
              />
              <div v-else class="image-fallback">อุทยานแห่งชาติดอยภูคา</div>
              <span class="spotlight-chip">แนะนำพิเศษ</span>
            </div>
            <div class="spotlight-body">
              <p class="section-tag">ไฮไลท์ธรรมชาติ</p>
              <h2>แนะนำ: อุทยานแห่งชาติดอยภูคา</h2>
              <p>
                เส้นทางลอยฟ้าหมายเลข 1256 พาคุณลัดเลาะสู่ผืนป่าดิบเขาอันอุดมสมบูรณ์
                ชมวิวทิวเขาสลับซับซ้อนที่จุดชมวิว 1,715 และออกตามหา
                <strong>“ดอกชมพูภูคา”</strong> พรรณไม้หายากที่บานสะพรั่งเพียงปีละครั้ง
              </p>
              <ul class="spotlight-facts">
                <li><strong>ช่วงเวลาน่าไป:</strong> กุมภาพันธ์ – มีนาคม (ชมพูภูคา) และ พ.ย. – ม.ค. (ทะเลหมอก)</li>
                <li><strong>พิกัด:</strong> ครอบคลุมพื้นที่ อ.ปัว และ อ.บ่อเกลือ จ.น่าน</li>
                <li><strong>จุดห้ามพลาด:</strong> ลานดูดาว, จุดชมวิว 1,715 และป่าเต่าร้างยักษ์</li>
              </ul>
              <button
                type="button"
                class="btn btn-primary"
                @click="openPlaceDetail(places[3])"
              >
                อ่านข้อมูลดอยภูคาแบบเต็ม
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- Attractions Grid with Filter & Search -->
      <section id="places" class="section places-section">
        <div class="container">
          <div class="section-head">
            <p class="section-tag">รวมจุดหมายปลายทาง</p>
            <h2>9 สถานที่ท่องเที่ยวห้ามพลาดในน่าน</h2>
            <p class="section-desc">
              ครอบคลุมทั้งวัดภูมินทร์ ดอยเสมอดาว บ่อเกลือ อุทยานแห่งชาติดอยภูคา
              และแลนด์มาร์กสำคัญอีกมากมาย เลือกกรองตามหมวดหมู่หรือกดดูรายละเอียดของแต่ละแห่งได้ทันที
            </p>
          </div>

          <div class="filter-bar">
            <div class="filter-tabs" role="tablist" aria-label="หมวดหมู่สถานที่ท่องเที่ยว">
              <button
                v-for="cat in categories"
                :key="cat.id"
                type="button"
                role="tab"
                :aria-selected="activeCategory === cat.id"
                class="filter-tab"
                :class="{ active: activeCategory === cat.id }"
                @click="activeCategory = cat.id"
              >
                {{ cat.label }}
              </button>
            </div>

            <div class="search-box">
              <input
                v-model="searchQuery"
                type="search"
                placeholder="ค้นหาชื่อสถานที่ หรืออำเภอ..."
                aria-label="ค้นหาสถานที่ท่องเที่ยว"
              />
            </div>
          </div>

          <div v-if="filteredPlaces.length > 0" class="places-grid">
            <article v-for="place in filteredPlaces" :key="place.id" class="place-card">
              <div class="card-media">
                <img
                  v-if="!failedImages[place.id]"
                  :src="place.image"
                  :alt="place.name + ' จังหวัดน่าน'"
                  loading="lazy"
                  @error="markImageFailed(place.id)"
                />
                <div v-else class="image-fallback">{{ place.name }}</div>
                <span class="card-badge">{{ place.badge }}</span>
                <span class="card-district">{{ place.district }}</span>
              </div>

              <div class="card-body">
                <p class="card-category">{{ place.categoryLabel }}</p>
                <h3 class="card-title">{{ place.name }}</h3>
                <p class="card-subtitle-en">{{ place.nameEn }}</p>
                <p class="card-desc">{{ place.shortDesc }}</p>

                <dl class="card-meta">
                  <div>
                    <dt>เวลาเปิด</dt>
                    <dd>{{ place.hours }}</dd>
                  </div>
                  <div>
                    <dt>ค่าเข้าชม</dt>
                    <dd>{{ place.fee }}</dd>
                  </div>
                  <div>
                    <dt>ช่วงน่าเที่ยว</dt>
                    <dd>{{ place.bestTime }}</dd>
                  </div>
                </dl>

                <button
                  type="button"
                  class="card-action"
                  @click="openPlaceDetail(place)"
                >
                  ดูรายละเอียดเพิ่มเติม
                  <span aria-hidden="true">→</span>
                </button>
              </div>
            </article>
          </div>

          <div v-else class="empty-state">
            <p>ไม่พบสถานที่ที่ตรงกับคำค้นหา “{{ searchQuery }}”</p>
            <button type="button" class="btn btn-primary" @click="resetFilters">
              แสดงสถานที่ทั้งหมด
            </button>
          </div>
        </div>
      </section>

      <!-- Cultural Mural Feature -->
      <section id="culture" class="section culture-section">
        <div class="container culture-grid">
          <div class="culture-visual">
            <div class="mural-frame">
              <img
                v-if="!failedImages.mural"
                :src="muralImage"
                alt="จิตรกรรมฝาผนังภายในพระอุโบสถวัดภูมินทร์ จังหวัดน่าน"
                loading="lazy"
                @error="markImageFailed('mural')"
              />
              <div v-else class="image-fallback portrait">จิตรกรรมฝาผนังวัดภูมินทร์</div>
            </div>
            <p class="photo-caption">
              จิตรกรรมฝาผนังภายในวัดภูมินทร์ · ภาพโดย Heinrich Damm (CC BY 2.0)
            </p>
          </div>

          <div class="culture-copy">
            <p class="section-tag tag-light">มรดกศิลปวัฒนธรรม</p>
            <h2>มนต์เสน่ห์จิตรกรรมฝาผนัง &amp; วิถีไทลื้อแห่งน่าน</h2>
            <p>
              จังหวัดน่านไม่ได้มีดีเพียงภูเขาและทะเลหมอก แต่ยังเป็นศูนย์รวมศิลปกรรมล้านนา–ไทลื้อที่ทรงคุณค่า
              ภายในพระอุโบสถวัดภูมินทร์มีภาพเขียนสีฝุ่นฝีมือครูช่าง <strong>หนานบัวผัน</strong>
              ที่ถ่ายทอดเรื่องราวพุทธประวัติควบคู่กับวิถีชีวิตชาวบ้าน การแต่งกาย และวัฒนธรรมในอดีตไว้อย่างมีชีวิตชีวา
            </p>
            <p>
              หนึ่งในภาพที่โด่งดังที่สุดคือภาพ <strong>“ปู่ม่านย่าม่าน”</strong> หรือ
              <em>กระซิบรักบันลือโลก</em> ซึ่งกลายเป็นแรงบันดาลใจด้านศิลปะและสัญลักษณ์แห่งความอบอุ่นของเมืองน่านจนถึงปัจจุบัน
            </p>

            <div class="culture-pillars">
              <div class="pillar">
                <strong>สถาปัตยกรรมล้านนา</strong>
                <span>ทรงจตุรมุข หลังคาลดหลั่น และงานปูนปั้นสีขาวอันประณีต</span>
              </div>
              <div class="pillar">
                <strong>ภูมิปัญญาไทลื้อ</strong>
                <span>ผ้าทอลายน้ำไหล เครื่องแต่งกาย และภาษาถิ่นอันไพเราะ</span>
              </div>
              <div class="pillar">
                <strong>ประเพณีดั้งเดิม</strong>
                <span>แข่งเรือยาวเมืองน่าน งานหกเป็งไหว้สาพระธาตุแช่แห้ง</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3-Day 2-Night Itinerary -->
      <section id="itinerary" class="section itinerary-section">
        <div class="container">
          <div class="section-head">
            <p class="section-tag">วางแผนการเดินทาง</p>
            <h2>แพลนเที่ยวน่าน 3 วัน 2 คืน</h2>
            <p class="section-desc">
              เส้นทางแนะนำสำหรับมือใหม่และสายเที่ยวชิล เก็บครบทั้งเมืองเก่าน่าน ดอยภูคา บ่อเกลือ และดอยเสมอดาว
            </p>
          </div>

          <div class="day-tabs" role="tablist" aria-label="เลือกวันเดินทาง">
            <button
              v-for="day in itineraryDays"
              :key="day.id"
              type="button"
              role="tab"
              :aria-selected="activeDayId === day.id"
              class="day-tab"
              :class="{ active: activeDayId === day.id }"
              @click="activeDayId = day.id"
            >
              <strong>{{ day.label }}</strong>
              <span>{{ day.title }}</span>
            </button>
          </div>

          <div class="itinerary-panel">
            <div class="itinerary-header">
              <h3>{{ currentDay.label }}: {{ currentDay.title }}</h3>
              <p>{{ currentDay.subtitle }}</p>
            </div>

            <div class="timeline">
              <div v-for="step in currentDay.schedule" :key="step.time" class="timeline-item">
                <div class="timeline-time">
                  <span class="slot-pill">{{ step.slot }}</span>
                  <strong>{{ step.time }}</strong>
                </div>
                <div class="timeline-content">
                  <h4>{{ step.activity }}</h4>
                  <p>{{ step.detail }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Local Food & Souvenirs -->
      <section id="food" class="section food-section">
        <div class="container">
          <div class="section-head">
            <p class="section-tag">กินดี อยู่ดี มีสไตล์</p>
            <h2>ของกินท้องถิ่นและของฝากขึ้นชื่อ</h2>
            <p class="section-desc">
              เสน่ห์อีกอย่างของการมาเที่ยวน่านคือรสชาติอาหารเหนือที่เป็นเอกลักษณ์เฉพาะถิ่น
              โดยเฉพาะเมนูหอมกลิ่นมะแขว่นและผลิตภัณฑ์จากชุมชน
            </p>
          </div>

          <div class="food-grid">
            <article
              v-for="(item, index) in localFoods"
              :key="item.name"
              class="food-card"
              :class="'accent-' + item.accent"
            >
              <div class="food-top">
                <span class="food-index">0{{ index + 1 }}</span>
                <span class="food-tag">{{ item.tag }}</span>
              </div>
              <h3>{{ item.name }}</h3>
              <p>{{ item.desc }}</p>
            </article>
          </div>
        </div>
      </section>

      <!-- Weather & Travel Guide -->
      <section id="guide" class="section guide-section">
        <div class="container">
          <div class="section-head">
            <p class="section-tag">เตรียมพร้อมก่อนเดินทาง</p>
            <h2>ช่วงเวลาที่ควรเที่ยว &amp; วิธีเดินทางไปน่าน</h2>
            <p class="section-desc">
              วางแผนเลือกฤดูกาลให้ตรงกับสไตล์ที่ชอบ พร้อมข้อมูลการเดินทางและคำแนะนำสำหรับเส้นทางภูเขา
            </p>
          </div>

          <div class="season-grid">
            <article v-for="s in seasons" :key="s.season" class="season-card">
              <div class="season-top">
                <span class="season-badge">{{ s.badge }}</span>
                <span class="season-temp">{{ s.temp }}</span>
              </div>
              <h3>{{ s.season }}</h3>
              <p class="season-months">{{ s.months }}</p>
              <p>{{ s.desc }}</p>
            </article>
          </div>

          <div class="transport-grid">
            <article v-for="opt in transportOptions" :key="opt.title" class="transport-card">
              <p class="transport-meta">{{ opt.meta }}</p>
              <h3>{{ opt.title }}</h3>
              <p>{{ opt.desc }}</p>
            </article>
          </div>
        </div>
      </section>

      <!-- Photo Gallery -->
      <section id="gallery" class="section gallery-section">
        <div class="container">
          <div class="section-head">
            <p class="section-tag">บันทึกความทรงจำ</p>
            <h2>แกลเลอรีภาพเมืองน่าน</h2>
            <p class="section-desc">
              คลิกที่ภาพใดก็ได้เพื่อเปิดดูขนาดใหญ่พร้อมคำบรรยายและเครดิตช่างภาพ
            </p>
          </div>

          <div class="gallery-grid">
            <button
              v-for="(photo, idx) in gallery"
              :key="photo.id"
              type="button"
              class="gallery-item"
              :class="{ 'span-wide': photo.span === 'wide' }"
              @click="openLightbox(idx)"
            >
              <img
                v-if="!failedImages[photo.id]"
                :src="photo.image"
                :alt="photo.title"
                loading="lazy"
                @error="markImageFailed(photo.id)"
              />
              <div v-else class="image-fallback">{{ photo.title }}</div>
              <span class="gallery-caption">
                <strong>{{ photo.title }}</strong>
                <small>{{ photo.subtitle }}</small>
              </span>
            </button>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="section faq-section">
        <div class="container faq-wrap">
          <div class="section-head">
            <p class="section-tag">ข้อควรรู้</p>
            <h2>คำถามที่พบบ่อยก่อนเที่ยวน่าน</h2>
          </div>

          <div class="faq-list">
            <div
              v-for="(item, idx) in faqs"
              :key="item.q"
              class="faq-item"
              :class="{ open: openFaqIndex === idx }"
            >
              <button
                type="button"
                class="faq-trigger"
                :aria-expanded="openFaqIndex === idx"
                @click="toggleFaq(idx)"
              >
                <span>{{ item.q }}</span>
                <span class="faq-icon" aria-hidden="true">{{ openFaqIndex === idx ? '−' : '+' }}</span>
              </button>
              <div v-show="openFaqIndex === idx" class="faq-answer">
                <p>{{ item.a }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="site-footer">
      <div class="container footer-grid">
        <div class="footer-brand">
          <div class="brand brand-footer">
            <span class="brand-mark" aria-hidden="true">น่าน</span>
            <span class="brand-text">
              <strong>ที่เที่ยวในจังหวัดน่าน</strong>
              <small>Nan Province Travel Showcase</small>
            </span>
          </div>
          <p>
            คู่มือแนะนำสถานที่ท่องเที่ยว วัฒนธรรม อาหารพื้นเมือง
            และเส้นทางยอดนิยมของจังหวัดน่าน
          </p>
          <p class="footer-author">จัดทำโดย สุชัจจ์ รัตนวิเวธน์ สทส.1/1</p>
        </div>

        <div class="footer-links">
          <h4>เมนูด่วน</h4>
          <ul>
            <li><a href="#places">สถานที่ท่องเที่ยวยอดนิยม</a></li>
            <li><a href="#culture">มรดกวัฒนธรรมไทลื้อ</a></li>
            <li><a href="#itinerary">แพลนเที่ยว 3 วัน 2 คืน</a></li>
            <li><a href="#food">ของกินและของฝาก</a></li>
            <li><a href="#guide">คู่มือการเดินทาง</a></li>
            <li><a href="#gallery">แกลเลอรีภาพเมืองน่าน</a></li>
          </ul>
        </div>

        <div class="footer-credits">
          <h4>เครดิตภาพถ่าย (Wikimedia Commons)</h4>
          <p>
            ภาพประกอบทั้งหมดเผยแพร่ภายใต้สัญญาอนุญาต Creative Commons โดยช่างภาพ:
            Takeaway, BerryJ, Kris4to, Piith.hant, Ellnik, Heinrich Damm,
            Jusung, Manoonp, K.Phothiwijit และ mohigan
          </p>
          <a href="#top" class="back-top">↑ กลับขึ้นด้านบน</a>
        </div>
      </div>

      <div class="footer-bottom">
        <div class="container">
          <span>© 2026 คู่มือที่เที่ยวในจังหวัดน่าน · สร้างด้วย Vue 3 &amp; Pure CSS</span>
        </div>
      </div>
    </footer>

    <!-- Attraction Detail Modal -->
    <div
      v-if="selectedPlace"
      class="modal-backdrop"
      role="dialog"
      aria-modal="true"
      :aria-label="selectedPlace.name"
      @click.self="closePlaceDetail"
    >
      <div class="modal-card">
        <button
          type="button"
          class="modal-close"
          aria-label="ปิดหน้าต่างรายละเอียด"
          @click="closePlaceDetail"
        >
          ×
        </button>

        <div class="modal-media">
          <img
            v-if="!failedImages[selectedPlace.id]"
            :src="selectedPlace.image"
            :alt="selectedPlace.name"
          />
          <div v-else class="image-fallback">{{ selectedPlace.name }}</div>
          <span class="modal-district">{{ selectedPlace.district }} · {{ selectedPlace.categoryLabel }}</span>
        </div>

        <div class="modal-body">
          <h2>{{ selectedPlace.name }}</h2>
          <p class="modal-en">{{ selectedPlace.nameEn }}</p>
          <p class="modal-desc">{{ selectedPlace.fullDesc }}</p>

          <div class="modal-meta-grid">
            <div>
              <small>เวลาเปิด–ปิด</small>
              <strong>{{ selectedPlace.hours }}</strong>
            </div>
            <div>
              <small>ค่าเข้าชม</small>
              <strong>{{ selectedPlace.fee }}</strong>
            </div>
            <div>
              <small>ช่วงน่าเที่ยว</small>
              <strong>{{ selectedPlace.bestTime }}</strong>
            </div>
          </div>

          <h3>ไฮไลท์ที่ไม่ควรพลาด</h3>
          <ul class="modal-highlights">
            <li v-for="point in selectedPlace.highlights" :key="point">{{ point }}</li>
          </ul>

          <div class="modal-tip">
            <strong>เคล็ดลับการเดินทาง:</strong> {{ selectedPlace.tips }}
          </div>

          <p class="modal-credit">เครดิตภาพ: {{ selectedPlace.credit }} (Wikimedia Commons)</p>
        </div>
      </div>
    </div>

    <!-- Gallery Lightbox -->
    <div
      v-if="currentLightboxPhoto"
      class="lightbox-backdrop"
      role="dialog"
      aria-modal="true"
      :aria-label="currentLightboxPhoto.title"
      @click.self="closeLightbox"
    >
      <button
        type="button"
        class="lightbox-close"
        aria-label="ปิดภาพขยาย"
        @click="closeLightbox"
      >
        ×
      </button>

      <button
        type="button"
        class="lightbox-nav prev"
        aria-label="ภาพก่อนหน้า"
        @click="stepLightbox(-1)"
      >
        ‹
      </button>

      <figure class="lightbox-figure">
        <img
          :src="currentLightboxPhoto.image"
          :alt="currentLightboxPhoto.title"
        />
        <figcaption>
          <strong>{{ currentLightboxPhoto.title }}</strong>
          <span>{{ currentLightboxPhoto.subtitle }} · ภาพโดย {{ currentLightboxPhoto.credit }}</span>
        </figcaption>
      </figure>

      <button
        type="button"
        class="lightbox-nav next"
        aria-label="ภาพถัดไป"
        @click="stepLightbox(1)"
      >
        ›
      </button>
    </div>
  </div>
  <PlaceCard/>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap');

:root {
  --nan-forest: #184437;
  --nan-forest-mid: #235d4b;
  --nan-forest-deep: #102a22;
  --nan-gold: #c68d2e;
  --nan-gold-light: #f6ebd4;
  --nan-terracotta: #b55939;
  --nan-bg: #f6f4ee;
  --nan-surface: #ffffff;
  --nan-surface-soft: #efece3;
  --nan-text: #1c2923;
  --nan-muted: #53635b;
  --nan-border: rgba(24, 68, 55, 0.12);
  --nan-shadow-sm: 0 4px 16px rgba(16, 42, 34, 0.06);
  --nan-shadow-md: 0 12px 34px rgba(16, 42, 34, 0.1);
  --nan-shadow-lg: 0 22px 54px rgba(16, 42, 34, 0.18);
  --nan-radius: 18px;
}

html {
  scroll-behavior: smooth;
}

body {
  display: block;
  margin: 0;
  padding: 0;
  background-color: var(--nan-bg);
  color: var(--nan-text);
  font-family:
    'Noto Sans Thai', 'Leelawadee UI', 'Thonburi', Tahoma, -apple-system, BlinkMacSystemFont,
    'Segoe UI', sans-serif;
  line-height: 1.65;
  overflow-x: hidden;
}

#app {
  display: block;
  width: 100%;
  max-width: none;
  margin: 0;
  padding: 0;
}

h1,
h2,
h3,
h4,
strong,
b,
dt {
  font-weight: 700;
}
</style>

<style scoped>
.nan-page {
  min-height: 100vh;
  background: var(--nan-bg);
  color: var(--nan-text);
}

.container {
  width: min(1200px, calc(100% - 2.5rem));
  margin: 0 auto;
}

.section {
  padding: 5.5rem 0;
}

.section-head {
  text-align: center;
  max-width: 720px;
  margin: 0 auto 3rem;
}

.section-tag {
  display: inline-block;
  margin-bottom: 0.75rem;
  padding: 0.35rem 1rem;
  border-radius: 999px;
  background: var(--nan-gold-light);
  color: #875912;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.02em;
}

.section-tag.tag-light {
  background: rgba(246, 235, 212, 0.16);
  color: #f3d28f;
}

.section-head h2 {
  font-size: clamp(1.8rem, 3.2vw, 2.5rem);
  line-height: 1.25;
  color: var(--nan-forest-deep);
  margin-bottom: 0.85rem;
}

.section-desc {
  color: var(--nan-muted);
  font-size: 1.02rem;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.85rem 1.7rem;
  border-radius: 999px;
  font-family: inherit;
  font-size: 0.96rem;
  font-weight: 600;
  text-decoration: none;
  border: 2px solid transparent;
  cursor: pointer;
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease,
    background-color 0.25s ease,
    color 0.25s ease;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn-gold {
  background: var(--nan-gold);
  color: #ffffff;
  box-shadow: 0 8px 22px rgba(198, 141, 46, 0.38);
}

.btn-gold:hover {
  background: #b07a21;
}

.btn-outline {
  background: rgba(255, 255, 255, 0.12);
  color: #ffffff;
  border-color: rgba(255, 255, 255, 0.55);
  backdrop-filter: blur(8px);
}

.btn-outline:hover {
  background: rgba(255, 255, 255, 0.22);
}

.btn-primary {
  background: var(--nan-forest);
  color: #ffffff;
  box-shadow: 0 8px 20px rgba(24, 68, 55, 0.22);
}

.btn-primary:hover {
  background: var(--nan-forest-mid);
}

/* Sticky Navbar */
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(246, 244, 238, 0.9);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid var(--nan-border);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 72px;
  gap: 1.5rem;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  text-decoration: none;
  color: var(--nan-forest-deep);
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 14px;
  background: linear-gradient(135deg, var(--nan-forest), var(--nan-forest-mid));
  color: #f8e5b8;
  font-size: 0.92rem;
  font-weight: 700;
  box-shadow: 0 4px 12px rgba(24, 68, 55, 0.28);
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.brand-text strong {
  font-size: 1.02rem;
  font-weight: 700;
}

.brand-text small {
  font-size: 0.74rem;
  color: var(--nan-muted);
  font-weight: 500;
}

.main-nav {
  display: flex;
  align-items: center;
  gap: 0.35rem;
}

.main-nav a {
  padding: 0.45rem 0.9rem;
  border-radius: 999px;
  text-decoration: none;
  color: var(--nan-text);
  font-size: 0.92rem;
  font-weight: 500;
  transition:
    background-color 0.2s ease,
    color 0.2s ease;
}

.main-nav a:hover {
  background: rgba(24, 68, 55, 0.08);
  color: var(--nan-forest);
}

.menu-toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 42px;
  height: 42px;
  border: 1px solid var(--nan-border);
  border-radius: 12px;
  background: var(--nan-surface);
  cursor: pointer;
  padding: 0 9px;
}

.menu-toggle span {
  display: block;
  height: 2px;
  width: 100%;
  background: var(--nan-forest-deep);
  border-radius: 2px;
}

/* Hero Section */
.hero {
  position: relative;
  min-height: 620px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  color: #ffffff;
  background: linear-gradient(135deg, #102a22 0%, #1d5141 100%);
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  filter: saturate(1.08);
  transform: scale(1.02);
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    180deg,
    rgba(12, 31, 25, 0.52) 0%,
    rgba(12, 31, 25, 0.6) 55%,
    rgba(12, 31, 25, 0.88) 100%
  );
}

.hero-content {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 5.5rem 0 3.5rem;
  max-width: 820px;
}

.hero-eyebrow {
  display: inline-block;
  padding: 0.4rem 1.15rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.14);
  border: 1px solid rgba(255, 255, 255, 0.28);
  backdrop-filter: blur(8px);
  color: #fae3b0;
  font-size: 0.9rem;
  font-weight: 500;
  margin-bottom: 1.4rem;
}

.hero-title {
  font-size: clamp(2.5rem, 6vw, 4.3rem);
  font-weight: 700;
  line-height: 1.15;
  margin-bottom: 1.2rem;
  text-shadow: 0 6px 24px rgba(0, 0, 0, 0.32);
}

.hero-subtitle {
  font-size: clamp(1rem, 2vw, 1.22rem);
  color: rgba(255, 255, 255, 0.92);
  max-width: 680px;
  margin: 0 auto 2.2rem;
  font-weight: 300;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.9rem;
  margin-bottom: 1.8rem;
}

.author-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.42rem 1.15rem;
  border-radius: 999px;
  background: rgba(16, 42, 34, 0.55);
  border: 1px solid rgba(246, 235, 212, 0.32);
  color: #f6ebd4;
  font-size: 0.9rem;
  font-weight: 500;
}

.hero-stats-wrap {
  position: relative;
  z-index: 1;
  padding-bottom: 2.2rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
  padding: 1.4rem 1.6rem;
  border-radius: var(--nan-radius);
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.22);
  backdrop-filter: blur(16px);
}

.stat-item {
  text-align: center;
  padding: 0.35rem 0.75rem;
  border-right: 1px solid rgba(255, 255, 255, 0.18);
}

.stat-item:last-child {
  border-right: none;
}

.stat-item strong {
  display: block;
  font-size: clamp(1.3rem, 2.4vw, 1.85rem);
  color: #fbe0a3;
  line-height: 1.2;
}

.stat-item span {
  font-size: 0.88rem;
  color: rgba(255, 255, 255, 0.88);
}

/* Spotlight Card (Doi Phu Kha) */
.spotlight-section {
  padding: 4.5rem 0 2rem;
}

.spotlight-card {
  display: grid;
  grid-template-columns: 1.12fr 1fr;
  background: var(--nan-surface);
  border-radius: 24px;
  overflow: hidden;
  border: 1px solid var(--nan-border);
  box-shadow: var(--nan-shadow-md);
}

.spotlight-media {
  position: relative;
  min-height: 360px;
  background: #d8e1dc;
}

.spotlight-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.spotlight-chip {
  position: absolute;
  top: 1.2rem;
  left: 1.2rem;
  padding: 0.4rem 1rem;
  border-radius: 999px;
  background: var(--nan-terracotta);
  color: #ffffff;
  font-size: 0.82rem;
  font-weight: 600;
  box-shadow: 0 6px 16px rgba(181, 89, 57, 0.4);
}

.spotlight-body {
  padding: 2.6rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  gap: 1rem;
}

.spotlight-body h2 {
  font-size: clamp(1.5rem, 2.6vw, 2rem);
  color: var(--nan-forest-deep);
  line-height: 1.3;
}

.spotlight-body p {
  color: var(--nan-muted);
}

.spotlight-facts {
  list-style: none;
  padding: 0;
  margin: 0.25rem 0 0.75rem;
  display: grid;
  gap: 0.55rem;
  width: 100%;
}

.spotlight-facts li {
  padding: 0.65rem 0.9rem;
  border-radius: 12px;
  background: var(--nan-bg);
  font-size: 0.92rem;
  color: var(--nan-text);
  border-left: 3px solid var(--nan-gold);
}

/* Filter Bar & Places Grid */
.filter-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 2.4rem;
}

.filter-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
}

.filter-tab {
  padding: 0.6rem 1.2rem;
  border-radius: 999px;
  border: 1px solid var(--nan-border);
  background: var(--nan-surface);
  color: var(--nan-text);
  font-family: inherit;
  font-size: 0.92rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.22s ease;
}

.filter-tab:hover {
  border-color: var(--nan-forest);
  color: var(--nan-forest);
}

.filter-tab.active {
  background: var(--nan-forest);
  color: #ffffff;
  border-color: var(--nan-forest);
  box-shadow: 0 6px 16px rgba(24, 68, 55, 0.24);
}

.search-box {
  flex: 1 1 240px;
  max-width: 310px;
}

.search-box input {
  width: 100%;
  padding: 0.68rem 1.1rem;
  border-radius: 999px;
  border: 1px solid var(--nan-border);
  background: var(--nan-surface);
  color: var(--nan-text);
  font-family: inherit;
  font-size: 0.92rem;
  outline: none;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.search-box input:focus {
  border-color: var(--nan-forest);
  box-shadow: 0 0 0 3px rgba(24, 68, 55, 0.12);
}

.places-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.75rem;
}

.place-card {
  display: flex;
  flex-direction: column;
  background: var(--nan-surface);
  border-radius: var(--nan-radius);
  overflow: hidden;
  border: 1px solid var(--nan-border);
  box-shadow: var(--nan-shadow-sm);
  transition:
    transform 0.28s ease,
    box-shadow 0.28s ease;
}

.place-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--nan-shadow-md);
}

.card-media {
  position: relative;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  background: #dce5e0;
}

.card-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.45s ease;
}

.place-card:hover .card-media img {
  transform: scale(1.06);
}

.card-badge {
  position: absolute;
  top: 0.85rem;
  left: 0.85rem;
  padding: 0.3rem 0.78rem;
  border-radius: 999px;
  background: rgba(16, 42, 34, 0.82);
  color: #fae3b0;
  font-size: 0.76rem;
  font-weight: 600;
  backdrop-filter: blur(6px);
}

.card-district {
  position: absolute;
  bottom: 0.85rem;
  right: 0.85rem;
  padding: 0.26rem 0.72rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.92);
  color: var(--nan-forest-deep);
  font-size: 0.76rem;
  font-weight: 600;
}

.card-body {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding: 1.45rem;
}

.card-category {
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--nan-terracotta);
  margin-bottom: 0.3rem;
}

.card-title {
  font-size: 1.24rem;
  color: var(--nan-forest-deep);
  line-height: 1.3;
}

.card-subtitle-en {
  font-size: 0.8rem;
  color: var(--nan-muted);
  margin-bottom: 0.75rem;
}

.card-desc {
  font-size: 0.92rem;
  color: #3f4e47;
  margin-bottom: 1.15rem;
}

.card-meta {
  display: grid;
  gap: 0.38rem;
  margin: auto 0 1.2rem;
  padding: 0.85rem;
  border-radius: 12px;
  background: var(--nan-bg);
  font-size: 0.82rem;
}

.card-meta div {
  display: flex;
  justify-content: space-between;
  gap: 0.75rem;
}

.card-meta dt {
  color: var(--nan-muted);
  font-weight: 600;
  white-space: nowrap;
}

.card-meta dd {
  color: var(--nan-text);
  text-align: right;
  margin: 0;
}

.card-action {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 0.72rem 1rem;
  border-radius: 12px;
  border: 1px solid rgba(24, 68, 55, 0.2);
  background: transparent;
  color: var(--nan-forest);
  font-family: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition:
    background-color 0.22s ease,
    color 0.22s ease;
}

.card-action:hover {
  background: var(--nan-forest);
  color: #ffffff;
}

.empty-state {
  text-align: center;
  padding: 3.5rem 1.5rem;
  border-radius: var(--nan-radius);
  background: var(--nan-surface);
  border: 1px dashed rgba(24, 68, 55, 0.28);
  color: var(--nan-muted);
}

.empty-state p {
  margin-bottom: 1.2rem;
}

/* Image Fallback */
.image-fallback {
  display: grid;
  place-items: center;
  width: 100%;
  height: 100%;
  padding: 1rem;
  text-align: center;
  background: linear-gradient(135deg, #214e40, #3d7561);
  color: #f6ebd4;
  font-weight: 600;
}

.image-fallback.portrait {
  min-height: 420px;
}

/* Culture Mural Spotlight */
.culture-section {
  background: linear-gradient(145deg, #102a22 0%, #194235 100%);
  color: #eef3f0;
}

.culture-grid {
  display: grid;
  grid-template-columns: 0.88fr 1.12fr;
  gap: 3.5rem;
  align-items: center;
}

.mural-frame {
  border-radius: 22px;
  overflow: hidden;
  border: 4px solid rgba(246, 235, 212, 0.26);
  box-shadow: var(--nan-shadow-lg);
  aspect-ratio: 4 / 5;
  max-height: 540px;
  background: #203b32;
}

.mural-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
  display: block;
}

.photo-caption {
  margin-top: 0.85rem;
  font-size: 0.82rem;
  color: rgba(238, 243, 240, 0.72);
  text-align: center;
}

.culture-copy h2 {
  font-size: clamp(1.75rem, 3vw, 2.35rem);
  color: #ffffff;
  line-height: 1.3;
  margin-bottom: 1.15rem;
}

.culture-copy p {
  color: rgba(238, 243, 240, 0.88);
  margin-bottom: 1rem;
  font-size: 1rem;
}

.culture-pillars {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-top: 1.8rem;
}

.pillar {
  padding: 1.15rem;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.14);
}

.pillar strong {
  display: block;
  color: #f6d58f;
  font-size: 0.96rem;
  margin-bottom: 0.35rem;
}

.pillar span {
  font-size: 0.85rem;
  color: rgba(238, 243, 240, 0.82);
}

/* Itinerary Section */
.itinerary-section {
  background: var(--nan-surface-soft);
}

.day-tabs {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-bottom: 1.75rem;
}

.day-tab {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.2rem;
  padding: 1.15rem 1.35rem;
  border-radius: 16px;
  border: 1px solid var(--nan-border);
  background: var(--nan-surface);
  color: var(--nan-text);
  font-family: inherit;
  cursor: pointer;
  text-align: left;
  transition: all 0.22s ease;
}

.day-tab strong {
  font-size: 0.92rem;
  color: var(--nan-terracotta);
}

.day-tab span {
  font-size: 0.98rem;
  font-weight: 600;
}

.day-tab.active {
  background: var(--nan-forest);
  color: #ffffff;
  border-color: var(--nan-forest);
  box-shadow: var(--nan-shadow-md);
}

.day-tab.active strong {
  color: #fae0a2;
}

.itinerary-panel {
  background: var(--nan-surface);
  border-radius: 22px;
  padding: 2.3rem;
  border: 1px solid var(--nan-border);
  box-shadow: var(--nan-shadow-sm);
}

.itinerary-header {
  border-bottom: 1px solid var(--nan-border);
  padding-bottom: 1.25rem;
  margin-bottom: 1.75rem;
}

.itinerary-header h3 {
  font-size: 1.4rem;
  color: var(--nan-forest-deep);
  margin-bottom: 0.3rem;
}

.itinerary-header p {
  color: var(--nan-muted);
}

.timeline {
  display: grid;
  gap: 1.15rem;
}

.timeline-item {
  display: grid;
  grid-template-columns: 150px 1fr;
  gap: 1.4rem;
  padding: 1.15rem 1.3rem;
  border-radius: 16px;
  background: var(--nan-bg);
  border-left: 4px solid var(--nan-gold);
}

.timeline-time {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.slot-pill {
  display: inline-block;
  width: fit-content;
  padding: 0.16rem 0.65rem;
  border-radius: 999px;
  background: var(--nan-gold-light);
  color: #875912;
  font-size: 0.76rem;
  font-weight: 600;
}

.timeline-time strong {
  font-size: 1rem;
  color: var(--nan-forest-deep);
}

.timeline-content h4 {
  font-size: 1.06rem;
  color: var(--nan-forest-deep);
  margin-bottom: 0.25rem;
}

.timeline-content p {
  color: var(--nan-muted);
  font-size: 0.94rem;
}

/* Food Section */
.food-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.4rem;
}

.food-card {
  padding: 1.7rem;
  border-radius: var(--nan-radius);
  background: var(--nan-surface);
  border: 1px solid var(--nan-border);
  box-shadow: var(--nan-shadow-sm);
  border-top: 4px solid var(--nan-forest);
  transition: transform 0.25s ease;
}

.food-card:hover {
  transform: translateY(-4px);
}

.food-card.accent-gold {
  border-top-color: var(--nan-gold);
}

.food-card.accent-terracotta {
  border-top-color: var(--nan-terracotta);
}

.food-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.95rem;
}

.food-index {
  font-size: 1.4rem;
  font-weight: 700;
  color: rgba(24, 68, 55, 0.22);
}

.food-tag {
  padding: 0.25rem 0.72rem;
  border-radius: 999px;
  background: var(--nan-bg);
  color: var(--nan-forest);
  font-size: 0.76rem;
  font-weight: 600;
}

.food-card h3 {
  font-size: 1.16rem;
  color: var(--nan-forest-deep);
  margin-bottom: 0.5rem;
}

.food-card p {
  font-size: 0.92rem;
  color: var(--nan-muted);
}

/* Seasons & Transport Guide */
.guide-section {
  background: var(--nan-surface-soft);
}

.season-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.4rem;
  margin-bottom: 1.75rem;
}

.season-card {
  padding: 1.75rem;
  border-radius: var(--nan-radius);
  background: var(--nan-surface);
  border: 1px solid var(--nan-border);
  box-shadow: var(--nan-shadow-sm);
}

.season-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.season-badge {
  padding: 0.28rem 0.78rem;
  border-radius: 999px;
  background: var(--nan-gold-light);
  color: #875912;
  font-size: 0.78rem;
  font-weight: 600;
}

.season-temp {
  font-size: 0.88rem;
  font-weight: 700;
  color: var(--nan-forest);
}

.season-card h3 {
  font-size: 1.18rem;
  color: var(--nan-forest-deep);
  margin-bottom: 0.2rem;
}

.season-months {
  font-size: 0.86rem;
  color: var(--nan-terracotta);
  font-weight: 600;
  margin-bottom: 0.65rem;
}

.season-card p:last-child {
  font-size: 0.92rem;
  color: var(--nan-muted);
}

.transport-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.2rem;
}

.transport-card {
  padding: 1.45rem;
  border-radius: 16px;
  background: var(--nan-forest);
  color: #eef3f0;
}

.transport-meta {
  font-size: 0.78rem;
  color: #fae0a2;
  font-weight: 600;
  margin-bottom: 0.35rem;
}

.transport-card h3 {
  font-size: 1.12rem;
  color: #ffffff;
  margin-bottom: 0.45rem;
}

.transport-card p {
  font-size: 0.88rem;
  color: rgba(238, 243, 240, 0.86);
}

/* Gallery */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.15rem;
}

.gallery-item {
  position: relative;
  padding: 0;
  border: none;
  border-radius: var(--nan-radius);
  overflow: hidden;
  aspect-ratio: 4 / 3;
  background: #dce5e0;
  cursor: pointer;
  text-align: left;
  box-shadow: var(--nan-shadow-sm);
}

.gallery-item.span-wide {
  grid-column: span 2;
  aspect-ratio: auto;
  min-height: 250px;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.45s ease;
}

.gallery-item:hover img {
  transform: scale(1.06);
}

.gallery-caption {
  position: absolute;
  inset: auto 0 0 0;
  padding: 2.2rem 1.1rem 1rem;
  background: linear-gradient(180deg, transparent 0%, rgba(12, 31, 25, 0.88) 100%);
  color: #ffffff;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.gallery-caption strong {
  font-size: 0.96rem;
}

.gallery-caption small {
  font-size: 0.78rem;
  color: rgba(255, 255, 255, 0.82);
}

/* FAQ Section */
.faq-section {
  background: var(--nan-surface-soft);
}

.faq-wrap {
  max-width: 860px;
}

.faq-list {
  display: grid;
  gap: 0.9rem;
}

.faq-item {
  background: var(--nan-surface);
  border-radius: 16px;
  border: 1px solid var(--nan-border);
  overflow: hidden;
  transition: box-shadow 0.2s ease;
}

.faq-item.open {
  box-shadow: var(--nan-shadow-sm);
}

.faq-trigger {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.2rem 1.45rem;
  border: none;
  background: transparent;
  color: var(--nan-forest-deep);
  font-family: inherit;
  font-size: 1.02rem;
  font-weight: 600;
  text-align: left;
  cursor: pointer;
}

.faq-icon {
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  flex-shrink: 0;
  border-radius: 50%;
  background: var(--nan-bg);
  color: var(--nan-forest);
  font-size: 1.2rem;
}

.faq-answer {
  padding: 0 1.45rem 1.35rem;
  color: var(--nan-muted);
  font-size: 0.95rem;
}

/* Footer */
.site-footer {
  background: var(--nan-forest-deep);
  color: rgba(238, 243, 240, 0.84);
  padding-top: 4rem;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1.2fr;
  gap: 2.5rem;
  padding-bottom: 3rem;
}

.brand-footer {
  color: #ffffff;
  margin-bottom: 1rem;
}

.brand-footer .brand-text small {
  color: rgba(246, 235, 212, 0.72);
}

.footer-brand p {
  font-size: 0.92rem;
  margin-bottom: 0.85rem;
}

.footer-author {
  display: inline-block;
  padding: 0.35rem 0.95rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
  color: #fae0a2;
  font-weight: 500;
}

.site-footer h4 {
  color: #ffffff;
  font-size: 1rem;
  margin-bottom: 1rem;
}

.footer-links ul {
  list-style: none;
  padding: 0;
  display: grid;
  gap: 0.55rem;
}

.footer-links a {
  color: rgba(238, 243, 240, 0.8);
  text-decoration: none;
  font-size: 0.92rem;
  transition: color 0.2s ease;
}

.footer-links a:hover {
  color: #fae0a2;
}

.footer-credits p {
  font-size: 0.86rem;
  line-height: 1.65;
  margin-bottom: 1.15rem;
}

.back-top {
  display: inline-block;
  padding: 0.5rem 1.1rem;
  border-radius: 999px;
  border: 1px solid rgba(250, 224, 162, 0.45);
  color: #fae0a2;
  text-decoration: none;
  font-size: 0.86rem;
  font-weight: 600;
  transition: background-color 0.2s ease;
}

.back-top:hover {
  background: rgba(250, 224, 162, 0.14);
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding: 1.25rem 0;
  font-size: 0.84rem;
  text-align: center;
  color: rgba(238, 243, 240, 0.68);
}

/* Detail Modal */
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 200;
  background: rgba(10, 26, 21, 0.72);
  backdrop-filter: blur(6px);
  display: grid;
  place-items: center;
  padding: 1.25rem;
}

.modal-card {
  position: relative;
  width: min(760px, 100%);
  max-height: 90vh;
  overflow-y: auto;
  background: var(--nan-surface);
  border-radius: 24px;
  box-shadow: var(--nan-shadow-lg);
}

.modal-close {
  position: sticky;
  top: 0.9rem;
  float: right;
  margin: 0.9rem 0.9rem -3rem 0;
  z-index: 5;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background: rgba(16, 42, 34, 0.82);
  color: #ffffff;
  font-size: 1.5rem;
  line-height: 1;
  cursor: pointer;
}

.modal-media {
  position: relative;
  aspect-ratio: 16 / 9;
  background: #dce5e0;
}

.modal-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.modal-district {
  position: absolute;
  bottom: 1rem;
  left: 1.25rem;
  padding: 0.35rem 0.9rem;
  border-radius: 999px;
  background: rgba(16, 42, 34, 0.85);
  color: #fae0a2;
  font-size: 0.82rem;
  font-weight: 600;
}

.modal-body {
  padding: 2rem;
}

.modal-body h2 {
  font-size: 1.7rem;
  color: var(--nan-forest-deep);
}

.modal-en {
  font-size: 0.9rem;
  color: var(--nan-muted);
  margin-bottom: 1rem;
}

.modal-desc {
  color: var(--nan-text);
  margin-bottom: 1.4rem;
}

.modal-meta-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.9rem;
  padding: 1rem;
  border-radius: 14px;
  background: var(--nan-bg);
  margin-bottom: 1.5rem;
}

.modal-meta-grid small {
  display: block;
  color: var(--nan-muted);
  font-size: 0.78rem;
}

.modal-meta-grid strong {
  font-size: 0.88rem;
  color: var(--nan-forest-deep);
}

.modal-body h3 {
  font-size: 1.08rem;
  color: var(--nan-forest-deep);
  margin-bottom: 0.65rem;
}

.modal-highlights {
  padding-left: 1.25rem;
  display: grid;
  gap: 0.4rem;
  margin-bottom: 1.4rem;
  color: var(--nan-text);
  font-size: 0.94rem;
}

.modal-tip {
  padding: 1rem 1.15rem;
  border-radius: 14px;
  background: var(--nan-gold-light);
  color: #5c3d0d;
  font-size: 0.92rem;
  margin-bottom: 1rem;
}

.modal-credit {
  font-size: 0.8rem;
  color: var(--nan-muted);
}

/* Gallery Lightbox */
.lightbox-backdrop {
  position: fixed;
  inset: 0;
  z-index: 220;
  background: rgba(8, 18, 15, 0.92);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 4rem;
}

.lightbox-figure {
  max-width: 1000px;
  width: 100%;
  margin: 0;
  text-align: center;
}

.lightbox-figure img {
  max-width: 100%;
  max-height: 76vh;
  border-radius: 14px;
  object-fit: contain;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
}

.lightbox-figure figcaption {
  margin-top: 1rem;
  color: #eef3f0;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.lightbox-figure figcaption span {
  font-size: 0.86rem;
  color: rgba(238, 243, 240, 0.72);
}

.lightbox-close,
.lightbox-nav {
  position: fixed;
  border: 1px solid rgba(255, 255, 255, 0.25);
  background: rgba(255, 255, 255, 0.12);
  color: #ffffff;
  border-radius: 50%;
  cursor: pointer;
  display: grid;
  place-items: center;
  transition: background-color 0.2s ease;
}

.lightbox-close:hover,
.lightbox-nav:hover {
  background: rgba(255, 255, 255, 0.24);
}

.lightbox-close {
  top: 1.4rem;
  right: 1.4rem;
  width: 44px;
  height: 44px;
  font-size: 1.65rem;
}

.lightbox-nav {
  top: 50%;
  transform: translateY(-50%);
  width: 48px;
  height: 48px;
  font-size: 2rem;
}

.lightbox-nav.prev {
  left: 1.25rem;
}

.lightbox-nav.next {
  right: 1.25rem;
}

/* Responsive Breakpoints */
@media (max-width: 1024px) {
  .places-grid,
  .food-grid,
  .season-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .transport-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .spotlight-card,
  .culture-grid {
    grid-template-columns: 1fr;
  }

  .culture-pillars {
    grid-template-columns: 1fr;
  }

  .mural-frame {
    max-width: 420px;
    margin: 0 auto;
  }

  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .gallery-item.span-wide {
    grid-column: span 2;
  }

  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 768px) {
  .section {
    padding: 3.8rem 0;
  }

  .menu-toggle {
    display: flex;
  }

  .main-nav {
    display: none;
    position: absolute;
    top: 72px;
    left: 0;
    right: 0;
    flex-direction: column;
    align-items: stretch;
    padding: 0.75rem 1.25rem 1.25rem;
    background: var(--nan-bg);
    border-bottom: 1px solid var(--nan-border);
    box-shadow: var(--nan-shadow-sm);
  }

  .main-nav.open {
    display: flex;
  }

  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .stat-item:nth-child(2) {
    border-right: none;
  }

  .places-grid,
  .food-grid,
  .season-grid,
  .transport-grid,
  .day-tabs,
  .gallery-grid,
  .footer-grid,
  .modal-meta-grid {
    grid-template-columns: 1fr;
  }

  .gallery-item.span-wide {
    grid-column: span 1;
    aspect-ratio: 4 / 3;
    min-height: 0;
  }

  .timeline-item {
    grid-template-columns: 1fr;
    gap: 0.5rem;
  }

  .spotlight-body,
  .itinerary-panel,
  .modal-body {
    padding: 1.5rem;
  }

  .search-box {
    max-width: none;
    width: 100%;
  }

  .lightbox-backdrop {
    padding: 1.5rem 0.75rem;
  }

  .lightbox-nav {
    width: 40px;
    height: 40px;
  }
}
</style>
