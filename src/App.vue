<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { supabase } from './supabase.js'

// 页面状态：home / room / lobby / character / magic / buff
const page = ref('home')
const characterTab = ref(1)

// ========== 新职业 / 出身 / 语言数据 ==========
const professions = {
  '剑士': {
    equipment: '所有刀剑类武器 & 轻甲+锁甲',
    ability: '回气：每场战斗最多可使用3次。回复3AP并且刷新行动次数',
    atk: 15, spd: 50, ap: 10,
    move: '首次移动的 3 格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '4AP'
  },
  '决斗家': {
    equipment: '刺剑+匕首 & 轻甲',
    ability: '决斗：每场战斗最多可使用1次。向一目标发起决斗，决斗中双方只能进行攻击，并且决斗持续到任意一方阵亡时才会结束进入下一个单位的回合',
    atk: 14, spd: 51, ap: 10,
    move: '4 格消耗 3 AP',
    attack: '2AP（最多2次）'
  },
  '斥候': {
    equipment: '长剑+刺剑 & 轻甲',
    ability: '游兵：移动距离永久+1，每次移动时获得等同于移动距离的额外ATK，持续到下一次攻击',
    atk: 14, spd: 55, ap: 12,
    move: '首次移动的 3 格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '3AP'
  },
  '【骨': {
    equipment: '匕首 & 所有类型护甲 & 小盾',
    ability: '天声回响：每场战斗开始时自动触发，使骨进入一种陶醉状态。在这种状态下骨将会根据天声的安排按照特定顺序攻击场上目标。在天声回响状态下骨的攻击无视SHD',
    atk: 1, spd: 48, ap: 8,
    move: '4 格消耗 2AP',
    attack: '2AP'
  },
  '蒸着骑士': {
    equipment: '大剑 & 重甲',
    ability: '爆燃驱动：获得特殊行动选项：加力燃烧。消耗1AP使下一次移动或者攻击获得增幅（移动：AP消耗固定减一；攻击：额外造成等于攻击伤害10%的火属性魔法伤害）使用本行动时还将会进行排气，对周边1格内所有单位（包括友军）造成10点物理伤害',
    atk: 21, spd: 40, ap: 15,
    move: '首次移动的 2格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '6AP'
  },
  '赏金猎人': {
    equipment: '长剑+手枪 & 锁甲',
    ability: '悬赏：每次敌人阵亡时额外获得1d20的PP。并且使用道具不具备次数限制',
    atk: 15, spd: 50, ap: 10,
    move: '首次移动的 3 格消耗 3 AP，之后每移动 1格消耗 2 AP',
    attack: '3AP'
  },
  '侍': {
    equipment: '长剑 & 轻甲+锁甲',
    ability: '刃心不乱：每场战斗开始时进行选择，以在本场战斗中获得特殊状态“架势”。\n反击架势：每次收到伤害之后，若目标位于攻击范围之内，则发动一次反击，伤害等同于受到伤害的一半\n迎击架势：每次发动攻击时，额外造成等同于攻击伤害50%的物理伤害。每回合1次',
    atk: 13, spd: 53, ap: 9,
    move: '首次移动的 3 格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '3AP'
  },
  '枪兵': {
    equipment: '任意长枪 & 轻甲+锁甲',
    ability: '一扫：每场战斗最多可使用2次。将周边1格内所有敌人击退1格，并附带一次攻击伤害',
    atk: 15, spd: 53, ap: 10,
    move: '首次移动的 3 格消耗 3 AP，之后每移动 1格消耗 2 AP',
    attack: '3AP'
  },
  '瓦尔基里': {
    equipment: '长枪 & 锁甲+重甲 & 小盾',
    ability: '驱亡卢恩：每场战斗最多使用1次。将场上任意一名阵亡复活至满血状态，并提供一回合异常状态免疫效果。',
    atk: 20, spd: 50, ap: 11,
    move: '首次移动的 4格消耗 3 AP，之后每移动 1格消耗 2 AP',
    attack: '4AP'
  },
  '骑枪兵': {
    equipment: '骑枪 & 锁甲+重甲 & 任意盾牌',
    ability: '断骨贯突：击杀任意单位时，将目标的尸体向后击飞5格。对行进路线上的敌人造成尸体最大HP30%的物理伤害',
    atk: 17, spd: 46, ap: 12,
    move: '首次移动的 3格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '4AP'
  },
  '无法改装师': {
    equipment: '任意长枪 & 锁甲',
    ability: '重铸：无法改装师可以携带任意刀剑，并可随时将刀剑熔铸进持有的长枪中，以此为长枪提供额外的增益。熔铸将会提供一项武器技能和刀剑50%的ATK加成。一柄长枪最多可熔铸两次\n长剑额外可以提供50%的属性加成；刺剑可以提供全额的ATK加成；大剑将额外提供1攻击距离；匕首将额外减少1点攻击时AP消耗',
    atk: 10, spd: 50, ap: 11,
    move: '首次移动的 4格消耗 5AP',
    attack: '4AP'
  },
  '风暴鱼猎手': {
    equipment: '长枪 & 手斧 & 轻甲',
    ability: '肢解：获得一项特殊行动“肢解”消耗5AP。仅限对HP小于等于25%的单位使用。风暴鱼猎手将持续施法，每回合对目标造成最大HP10%的纯粹伤害，最多可持续施法三回合。收到伤害时停止施法。被肢解的目标将被跳过回合且无法行动。\n（面对boss时效果改为每回合造成150%攻击伤害；boss可以行动但移动格减半）',
    atk: 18, spd: 45, ap: 10,
    move: '首次移动的 3 格消耗 3 AP，之后每移动 1格消耗 2 AP',
    attack: '3AP'
  },
  '步枪兵': {
    equipment: '步枪+手枪 & 任意护甲',
    ability: '射击阵地建立：获得特殊行动“建立射击阵地”消耗6AP。在当前位置建立射击阵地，获得特殊状态“必中”，使攻击距离翻倍且无法获得SHD。移动时阵地解除',
    atk: 16, spd: 45, ap: 10,
    move: '移动 3 格消耗 3 AP',
    attack: '3AP'
  },
  '无赖': {
    equipment: '手枪 & 轻甲+锁甲',
    ability: '帮派战术：无赖可以在战斗地图中任意【障碍物】附近进行1d20检定，根据结果将有可能获得帮派道具。\n无赖额外拥有+15背包格',
    atk: 15, spd: 50, ap: 10,
    move: '初次移动的 4 格消耗 3 AP，之后每移动 1格消耗 2 AP',
    attack: '3AP'
  },
  '军官': {
    equipment: '霰弹枪 & 任意护甲 & 小盾',
    ability: '冲锋！：获得特殊行动“冲锋！”消耗10AP。带领所有友军向指定方向前进5格。对沿途的单位造成一次攻击伤害',
    atk: 10, spd: 48, ap: 10,
    move: '初次移动的 3 格消耗 4 AP，之后每移动 1格消耗 2 AP',
    attack: '3AP'
  },
  '处刑者': {
    equipment: '巨斧 & 任意护甲',
    ability: '丧钟：处刑者的攻击将不会造成伤害，而是施加等额特殊状态“丧钟”。攻击拥有60层“丧钟”的单位时将直接处决目标。任何目标仅可被处决一次。施加“丧钟”时无视目标的DEF，但是会被SHD抵挡\n（面对BOSS时：无法处决但是可以造成一次等于目标最大生命值50%的物理伤害）',
    atk: 18, spd: 45, ap: 10,
    move: '首次移动的 2格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '4AP'
  },
  '丛林卫士': {
    equipment: '手斧 & 轻甲+锁甲 & 小盾',
    ability: '环保战术：丛林卫士可以在副手栏同时装备小盾和手斧。\n丛林卫士可以将手斧丢出，攻击最远3格外的敌人。这种情况下使用枪械判定。\n当装备的手斧全部丢出后，丛林卫士将无法发动攻击直到捡回手斧。经过或停在手斧所在格即可自动捡回手斧',
    atk: 15, spd: 58, ap: 15,
    move: '首次移动的 2格消耗 7 AP，之后每移动 1 格消耗 1 AP',
    attack: '2AP（每回合最多两次）'
  },
  '弓箭手': {
    equipment: '长弓 & 轻甲',
    ability: '暗杀：每场战斗最多使用2次。对最远攻击距离+1外的敌人发动偷袭。造成一次攻击伤害，本次伤害无视目标的DEF和SHD，并且不会触发目标身上大多数的“毅力”效果',
    atk: 15, spd: 50, ap: 10,
    move: '初次移动的 3 格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '3AP'
  },
  '弩兵': {
    equipment: '弩枪 & 锁甲+重甲',
    ability: '压制进军：每场战斗最多使用2次。对面前5格内的所有敌人发动一次扫射，造成攻击伤害。每名被伤害的敌人在三回合中-6DEF -6SPD',
    atk: 10, spd: 40, ap: 12,
    move: '首次移动的 2格消耗 3 AP，之后每移动 1 格消耗 3 AP',
    attack: '3AP'
  },
  'Caster': {
    equipment: '任意法杖 & 任意魔导书 & 任意护甲',
    ability: '魔导学途：Caster没有被动技能栏和主动技能栏，而是拥有4个魔术栏*1。Caster无法进行攻击，而是发动魔术进行攻击',
    atk: 15, spd: 50, ap: 10,
    move: '初次移动的 3 格消耗 4 AP，之后每移动 1 格消耗 2 AP',
    attack: '~'
  },
  'Warlock': {
    equipment: '魔杖 & 活体魔导书 & 任意护甲',
    ability: '契约：Warlock没有被动技能栏和主动技能栏，而是拥有3个契约栏*2。Warlock无法进行攻击，而是召唤契约的【召唤物】进行攻击。召唤将消耗10%的HP。Warlock还可以选择失去1/4的最大HP为召唤物提升等额最大生命值',
    atk: 15, spd: 46, ap: 10,
    move: '移动2格消耗 3 AP',
    attack: '~'
  },
  '雨】': {
    equipment: '魔棒 & 匕首 & 轻甲',
    ability: '巫毒萨满：雨没有被动技能栏和主动技能栏，而是拥有4个巫毒被动栏*3。\n雨可以通过攻击将敌人转变为自己的友军，或者复活尸体建立亡灵大军。这些单位没有上限，但是拥有时间限制',
    atk: 15, spd: 48, ap: 10,
    move: '初次移动的 4格消耗 3 AP，之后每移动 1 格消耗 2 AP',
    attack: '3AP'
  }
}

const origins = {
  '莱茵帝国': {
    skills: { athletics: 2, animal: 2 },
    desc: '倘若说世界的中心是没有尽头的大海俄科阿诺斯的话，那么帝国即是位于世界西方止境的偏僻苦土。虽然领土宽广，但是这里只有无尽的岩石与贫瘠的土壤，若要说这里有什么充满生机的活物，也唯有无数狞猛的野兽。因此长期没有形成正式的国家，只有零散的僭主都市与联邦用于开采煤矿的殖民地。因为土地过于贫瘠，加之地势崎岖交通不便。联邦甚至没有将这个穷乡僻壤收作领土的想法。讽刺的是，在帝国境内贫瘠的土壤中，最有可能存活下来的农作物是食不饱腹的酸性葡萄。直到数百年前，帝国的祖王与帝国的荣光凭借着一种超绝兵器，一举吞并了所有僭主都市，并举兵将少数联邦殖民地驱逐。建立了统一的莱茵帝国。煤炭是造物诸神留给这无祝福之地的恩惠，随着蒸汽技术的不断发展，帝国境内丰富的煤矿储备使得它在世界市场中总是能占据一席之地。这也給了这个国王延续未来的希望——在这个依靠军事与武器维持统治的国家，食物 日用品极度依赖进口。\n\n帝国出身之人大多給人一种“活着的岩石”的英武之感，同时，那坚硬的面庞上也没有多少希望的光芒。长期生活在地势险恶之地，应对不同的猛兽使得莱茵人都身手矫健，并熟知应当如何面对凶兽。*运动+2，驯兽+2*'
  },
  '芬奇联邦': {
    skills: { medicine: 2, survival: 4 },
    desc: '世界西方最丰饶的大陆上建立的强大联邦中的国家之一。冰雪之地芬奇。位于大陆的最北方，以旅游胜地而闻名。在联邦之中并没有多少话语权，宛若一个贵族家庭中没有主见的末子一般。境内常年降雪，但是气温尚且可以忍受，加之存在着据说是只有芬奇境内才能看到的极光绝景，使得这里成为各国贵族都乐于前来度假之地。同时芬奇人憨厚，热情的品格也在世界之中享有好名声。没有人不想在温暖的泥屋中来上一杯云梅热麦酒。\n\n芬奇人大多体格壮实，留着看起来颇为憨厚的大胡子。不过，不要因此认为芬奇人都是一群愚笨之人。他们充满了如何在寒冷中生存下来的技巧与知识。据说，最受欢迎的野外探险向导正是芬奇人。*医疗+2，求生+4*'
  },
  '风之乡': {
    skills: { acrobatics: 5 },
    desc: '那是世界中心的风暴之地。连岛屿都算不上的大型礁石上存在着风之乡的渔民国家。这里是世界上最寒冷的地区之一，终日无尽的暴风与暴雨可以轻而易举的夺取人类姓名。这里的居民们在礁石之中挖掘岩洞，建立了村庄。依靠狩猎凶猛的风暴鱼为生。几个世纪之前，随着第一批风之乡渔民乘坐着渔船抵达联邦境内，人们才知道在世界中心原来还有人迹存在。同时，人们也随之发现只有风之乡渔民们使用风暴鱼素材制作的渔船才能突破哪里的暴风，抵达风之乡。\n\n风之乡的渔民们都是运动健将，也是老练的猎手。他们总是对风之乡以外的一切感到好奇。暴风的肆虐练就了他们惊人的特异运动能力。毕竟，如果连风之乡的暴风都无法吹倒渔民，还有什么能让他们跌倒呢？*特技+5*'
  },
  '所罗门尼亚': {
    skills: { persuasion: 3, knowledge: 2, intimidate: 1 },
    desc: '“商卖无常，商会定夺”。世界东方赤道的沙漠大陆所罗门尼亚是全球知名的商贸之地，同时也是宗教圣地。这里并没有严格意义上的国家与邦联，而是由商会经营的商业圈代替——多为由圆形城墙所包围的要塞。所罗门尼亚欢迎任何人前来交易，但同时，在这片沙漠之上，商会的意见乃是与神意同等的绝对权威。\n\n无论是否从事商业——虽然大多数所罗门尼亚人的确都从事商业，他们都从小受邻人耳目渲染，深知协商的技巧。事实上，这幅口才在商贸以外也能排上用场。*说服+3，知识+2，威吓+1*'
  }
}

const languageList = ['莱茵语', '联邦语', '联邦语芬奇方言', '风之乡语', '所罗门尼亚语']

const damageTypes = [
  { name: '物理伤害', desc: '物理性质的伤害，会被目标的DEF所降低。受SHD影响' },
  { name: '魔法伤害', desc: '魔法性质的伤害，会被目标的RES所降低。受SHD影响' },
  { name: '纯粹伤害', desc: '至高伤害，无视目标的DEF和RES。受SHD影响' },
  { name: '虚无伤害', desc: '独特伤害，会被目标的DEF与RES总和的一半降低。无视SHD' }
]


const newLangName = ref('')
const newLangLevel = ref(1)

function confirmProfession() {
  if (!currentCharacter.value?.profession) return
  if (!confirm('确认后职业将无法更改，确定吗？')) return
  currentCharacter.value.profession_locked = true
  saveCharacter(false)
}

function addLanguage() {
  if (!newLangName.value) return
  if (!Array.isArray(currentCharacter.value.languages)) currentCharacter.value.languages = []
  currentCharacter.value.languages.push({ name: newLangName.value, level: newLangLevel.value })
  newLangName.value = ''
}

function confirmOrigin() {
  if (!currentCharacter.value?.origin) return
  if (!confirm('确认后出身将无法更改，并立即应用技能加成，确定吗？')) return
  const o = origins[currentCharacter.value.origin]
  if (o && o.skills) {
    for (const [k, v] of Object.entries(o.skills)) {
      currentCharacter.value.skills[k] = (currentCharacter.value.skills[k] || 1) + v
    }
  }
  // auto language
  const langMap = { '莱茵帝国': '莱茵语', '芬奇联邦': '联邦语芬奇方言', '风之乡': '风之乡语', '所罗门尼亚': '所罗门尼亚语' }
  const native = langMap[currentCharacter.value.origin]
  if (native) {
    if (!Array.isArray(currentCharacter.value.languages)) currentCharacter.value.languages = []
    if (!currentCharacter.value.languages.some(l => l.name === native)) {
      currentCharacter.value.languages.push({ name: native, level: 2 })
    }
  }
  currentCharacter.value.origin_locked = true
  saveCharacter(false)
}

// ========== 魔术 / 契约 / 巫毒数据（新版）==========
const magicCatalog = [
  { name: '西风冰铠', desc: '赋予自身+8SHD，下一次收到伤害时，对攻击者造成8点冰属性魔法伤害。（AP4）（CD2）', initial: true },
  { name: '赐福', desc: '选择任意距离内最多三个敌我双方目标给予赐福。使其获得三回合“必中”状态。（AP6）（CD5）', initial: true },
  { name: '过耀射线', desc: '向最远6格外发射一道射线，受影响的敌人将受到25点火属性魔术伤害，并被施加一回合伤口异常“盲目”（盲目单位发动攻击时，目标的EVA被视为三倍）。（AP6）（CD3）', initial: true },
  { name: '至圣斩', desc: '对最远1格内的单一目标发动斩击，对其造成30点光属性魔法伤害。（AP5）（CD2）', initial: true },
  { name: '琉璃剑舞', desc: '召唤一把琉璃剑，对任何靠近施法者2格内的敌人自动发起攻击，造成20点物理伤害。（AP4）（每场仅可使用一次）', initial: true },
  { name: '庇护湖潭', desc: '对最远3格外的单一目标发动水流攻击，造成28点水属性魔法伤害。并使自己与目标各自向后退一格。（AP4）（CD3）', initial: true },
  { name: '自缚之咒', desc: '对场上所有敌人施加诅咒，每当敌人的攻击命中时，自身受到100%的反弹伤害。持续一次。（AP7）（CD5）', initial: false },
  { name: '冰暴雾', desc: '向前方2×3范围内发射冰雾，对所有敌人造成40点冰属性魔法伤害，并使其移动格减半持续一回合。（AP6）（CD5）', initial: false },
  { name: '地狱嘶吼', desc: '发出一阵可怖的咆哮，对所有友军造成6点纯粹伤害。随后对场上所有敌人造成66点火属性魔法伤害。并对所有敌人施加一回合精神异常状态“恐惧”（被恐惧的单位在自己的回合内将会强制向后进行一次移动，随后恢复正常）。（AP6）（CD6）', initial: false },
  { name: '仄费洛斯之爪', desc: '召唤仄费洛斯的打击对任意距离内的单一目标造成38点风属性魔法伤害。随后每回合都可以消耗1AP继续对该目标重新释放仄费洛斯之爪直到目标死亡。（AP10）（CD0）', initial: false }
]

const contractCatalog = [
  { name: '突击猪', desc: 'HP-30 ATK-20 DEF-8 RES-1 EVA-1 攻击距离-0 移动格-5 重新召唤cd：3回合 被动：猪突猛进：突击猪无法在移动时转弯。突击猪的移动可以将敌人撞飞，使其向后被击退1格。若撞到【障碍物】或任意单位，则目标将被施加异常状态“眩晕”一回合', initial: true },
  { name: '迷你骸骨战士', desc: 'HP-8 ATK-28 DEF-6 RES-0 EVA-3 攻击距离-1 移动格-4 重新召唤cd：1回合 主动：我必须集结骸骨部队：驱散所有拥有“迷你骸骨部队”技能的友军的debuff，并为所有该类友军回复100%的HP。（cd0） 被动：迷你骸骨部队：场上每存在一名“迷你骸骨部队”友军，“迷你骸骨部队”类型的召唤物上限+1', initial: true },
  { name: '迷你骸骨射手', desc: 'HP-5 ATK-36 DEF-1 RES-0 EVA-3 攻击距离-4 移动格-2 重新召唤cd：1回合 主动：直到膝盖骨中了一箭：对攻击距离内的任意单一目标发动一次射击，造成攻击伤害。场上每存在一名除自己以外拥有“迷你骸骨部队”的友军，就额外造成一次伤害。（cd3） 被动：迷你骸骨部队：场上每存在一名“迷你骸骨部队”友军，“迷你骸骨部队”类型的召唤物上限+1', initial: true },
  { name: '沼泽蜥蜴', desc: 'HP-56 ATK-23 DEF-38 RES-（-20） EVA-0 攻击距离-0 移动格-0 重新召唤cd：4回合 被动：呱！：沼泽蜥蜴无法进行主动移动，无法发动攻击。沼泽蜥蜴会舔舐所有经过自身周边3格内的敌人，对他们造成攻击伤害。舔舐还会驱散目标的1个增益效果。', initial: true },
  { name: '龙骸白狼', desc: 'HP-24 ATK-30 DEF-10 RES-10 EVA-1 攻击距离-0 移动格-5 重新召唤cd：5回合 主动：不愈撕咬：对攻击距离内的任意单一目标发动撕咬，造成等同于目标最大生命值20%的物理伤害。（cd3） 被动：龙骸：龙骸白狼在被召唤时获得特殊状态“龙骸”，龙骸将提供30点SHD，+12ATK，+1攻击距离，并且使龙骸白狼的攻击伤害类型变为虚无伤害。当龙骸提供的30点SHD失效时，特殊状态“龙骸”将被驱散', initial: false },
  { name: '巨型史莱姆', desc: 'HP-100 ATK-32 DEF-20 RES-0 EVA-0 攻击距离-2 移动格-3 重新召唤cd：6回合 被动：嘶莱嘶莱嘶嘶：每次巨型史莱姆发动攻击时，它会跳跃到攻击对象所在格，并额外造成一次等同于当前HP20%的物理伤害。', initial: false },
  { name: '金蛇', desc: 'HP-88 ATK-88 DEF-88 RES-88 EVA-88 攻击距离-0 移动格-8 主动：轮转之皮：仅限对攻击距离内当前HP小于等于10的敌人使用。将目标处决，随后驱散两层特殊状态“褪色” 被动：不完美存在：金蛇每回合都会劣化，每一回合结束时，获得一次特殊状态“褪色”，每层褪色会使金蛇减少22点HP, ATK, DEF, RES和80点EVA和2点移动格。褪色最多可叠加3层。', initial: false },
  { name: '枭熊', desc: 'HP-70 ATK-42 DEF-25 RES-10 EVA-1 攻击距离-1 移动格-4 被动：传奇生物：枭熊默认拥有20点SHD。并且第一次HP低于15点时回复20点HP', initial: false },
  { name: '沙漠蠕虫', desc: 'HP-1 ATK-1 DEF-0 RES-0 EVA-8 攻击距离-0 移动格-1 主动：穿行：钻入地下进行移动，最远移动3格，移动时可进行转向。 被动：感染：每当沙漠蠕虫发动攻击时，它将感染目标。每回合使被感染者失去50%的最大生命值。当目标的最大生命值降至0时将会诞生一只新的蠕虫。（对boss无效）', initial: false }
]

const voodooCatalog = [
  { name: '祈雨术', desc: '每当自己的回合开始时，可以进行一次1d20判定。若结果大于等于15，则场地变为降雨天气', initial: true },
  { name: '骨头缠身', desc: '场上没存在一名阵亡的敌人，DEF+3', initial: true },
  { name: '巫毒娃娃', desc: '第一次死亡时用一个巫毒娃娃来规避死亡，保留1点HP。本技能不被视为“毅力”', initial: true },
  { name: '求生秘方', desc: '每回合第一次移动时进行1d20判定。将会有机会找到可食用的食物', initial: true },
  { name: '肃正鸣钟', desc: '当场地为降雨天气时，每过3回合将会对所有敌人进行雷击。造成50点雷属性魔法伤害', initial: true },
  { name: '尸毒术', desc: '任意敌人阵亡时将会散发特殊的气味，使所有其他敌人向气味来源移动2格', initial: true },
  { name: '巴胡力替控噶', desc: '+20最大HP，+10最大HP，+0最大HP，+巴胡力替控噶最大HP', initial: true },
  { name: '不眠之梦', desc: '免疫移动格增加或减少效果', initial: true }
]

// 思维学库相关
const LIBRARY_SIZE = 8

function ensureLibrary() {
  if (!currentCharacter.value) return
  if (!Array.isArray(currentCharacter.value.skillLibrary)) {
    currentCharacter.value.skillLibrary = []
  }
}

function addToLibrary(entry) {
  if (!currentCharacter.value) return
  ensureLibrary()
  const lib = currentCharacter.value.skillLibrary
  if (lib.length >= LIBRARY_SIZE) {
    alert('思维学库已满（最多8个）')
    return false
  }
  if (lib.some(s => s.name === entry.name && s.type === entry.type)) {
    alert('学库中已有此技能')
    return false
  }
  lib.push({ ...entry, id: Date.now() + Math.random() })
  return true
}

function equipFromLibrary(index, slotKey) {
  if (!currentCharacter.value) return
  ensureLibrary()
  const skill = currentCharacter.value.skillLibrary[index]
  if (!skill) return
  if (!currentCharacter.value.equippedSkills) currentCharacter.value.equippedSkills = {}
  currentCharacter.value.equippedSkills[slotKey] = { ...skill }
}

function unequipSlot(slotKey) {
  if (!currentCharacter.value?.equippedSkills) return
  delete currentCharacter.value.equippedSkills[slotKey]
}

function removeFromLibrary(index) {
  if (!currentCharacter.value) return
  ensureLibrary()
  const removed = currentCharacter.value.skillLibrary.splice(index, 1)[0]
  // 如果已装备，也卸下
  if (currentCharacter.value.equippedSkills) {
    for (const key in currentCharacter.value.equippedSkills) {
      if (currentCharacter.value.equippedSkills[key]?.name === removed?.name) {
        delete currentCharacter.value.equippedSkills[key]
      }
    }
  }
}

// 初始技能选择
const initialSelecting = ref(false)
const initialChoices = ref([])
const initialSelected = ref([])

function startInitialSelect() {
  if (!currentCharacter.value) return
  const p = currentCharacter.value.profession
  initialSelected.value = []
  if (p === 'Caster') {
    initialChoices.value = magicCatalog.filter(m => m.initial).map(m => ({ ...m, type: 'magic' }))
    initialSelecting.value = true
  } else if (p === 'Warlock') {
    initialChoices.value = contractCatalog.filter(c => c.initial).map(c => ({ ...c, type: 'contract' }))
    initialSelecting.value = true
  } else if (p === '雨】') {
    initialChoices.value = voodooCatalog.map(v => ({ ...v, type: 'voodoo' }))
    initialSelecting.value = true
  } else {
    // 常规职业：三轮三选一
    initialRound.value = 0
    initialSelected.value = []
    rollRegularInitialChoices()
    initialSelecting.value = true
  }
}

const initialRound = ref(0)

function rollRegularInitialChoices() {
  const used = new Set(initialSelected.value.map(s => s.name))
  const pool = activeSkillPool.filter(s => !used.has(s.name))
  initialChoices.value = randomChoices(pool, 3).map(s => ({ ...s, type: 'active' }))
}

function confirmRegularRound() {
  if (initialSelected.value.length !== initialRound.value + 1) {
    alert('请在本轮选择一个技能')
    return
  }
  if (initialRound.value < 2) {
    initialRound.value++
    rollRegularInitialChoices()
  } else {
    // 三轮完成，加入学库
    ensureLibrary()
    for (const item of initialSelected.value) {
      if (!currentCharacter.value.skillLibrary.some(s => s.name === item.name)) {
        currentCharacter.value.skillLibrary.push({ ...item, id: Date.now() + Math.random() })
      }
    }
    currentCharacter.value.initial_skills_chosen = true
    initialSelecting.value = false
    saveCharacter(true)
    alert('初始主动技能已加入学库')
  }
}

function toggleInitialSelect(item) {
  const p = currentCharacter.value?.profession
  const isSpecial = ['Caster','Warlock','雨】'].includes(p)
  if (!isSpecial) {
    // 常规职业每轮只选一个
    const roundStart = initialRound.value
    if (initialSelected.value.length > roundStart) {
      initialSelected.value.pop()
    }
    initialSelected.value.push(item)
    return
  }
  const idx = initialSelected.value.findIndex(s => s.name === item.name)
  if (idx >= 0) {
    initialSelected.value.splice(idx, 1)
  } else {
    const max = p === 'Caster' ? 4 : p === 'Warlock' ? 3 : 4
    if (initialSelected.value.length >= max) {
      alert(`最多选择 ${max} 个`)
      return
    }
    initialSelected.value.push(item)
  }
}

function confirmInitialSelect() {
  if (!currentCharacter.value) return
  ensureLibrary()
  const p = currentCharacter.value.profession
  const required = p === 'Caster' ? 4 : p === 'Warlock' ? 3 : p === '雨】' ? 4 : 3
  if (initialSelected.value.length !== required) {
    alert(`请选择恰好 ${required} 个`)
    return
  }
  for (const item of initialSelected.value) {
    if (!currentCharacter.value.skillLibrary.some(s => s.name === item.name)) {
      currentCharacter.value.skillLibrary.push({ ...item, id: Date.now() + Math.random() })
    }
  }
  currentCharacter.value.initial_skills_chosen = true
  initialSelecting.value = false
  saveCharacter(true)
  alert('初始技能已加入学库')
}

// GM 发放技能到指定角色的学库
const grantSkillTargetId = ref('')
const grantSkillType = ref('magic') // magic / contract / voodoo / active
const grantSkillName = ref('')

async function clearPlayerProfession() {
  if (!isGM.value) return
  if (!grantSkillTargetId.value) {
    alert('请先在上方选择目标角色')
    return
  }
  if (!confirm('确定清空该角色的职业吗？职业锁定将被解除。')) return
  const { error } = await supabase
    .from('characters')
    .update({
      profession: '',
      profession_locked: false
    })
    .eq('id', grantSkillTargetId.value)
  if (error) {
    alert('清空失败：' + error.message)
  } else {
    alert('已清空该角色的职业')
    loadCharacters()
  }
}

async function grantSkillToLibrary() {
  if (!isGM.value) return
  if (!grantSkillTargetId.value || !grantSkillName.value) {
    alert('请选择目标和技能')
    return
  }
  const target = characters.value.find(c => c.id === grantSkillTargetId.value)
  if (!target) return

  let entry = null
  if (grantSkillType.value === 'magic') {
    entry = magicCatalog.find(m => m.name === grantSkillName.value)
  } else if (grantSkillType.value === 'contract') {
    entry = contractCatalog.find(c => c.name === grantSkillName.value)
  } else if (grantSkillType.value === 'voodoo') {
    entry = voodooCatalog.find(v => v.name === grantSkillName.value)
  }
  if (!entry) {
    alert('未找到该技能')
    return
  }

  // 读取目标角色当前数据
  const { data: charData, error: fetchErr } = await supabase
    .from('characters')
    .select('skill_library')
    .eq('id', grantSkillTargetId.value)
    .single()
  if (fetchErr) {
    alert('读取角色失败：' + fetchErr.message)
    return
  }
  let lib = charData?.skill_library || []
  if (!Array.isArray(lib)) lib = []
  if (lib.length >= LIBRARY_SIZE) {
    alert('目标学库已满')
    return
  }
  if (lib.some(s => s.name === entry.name)) {
    alert('目标学库已有此技能')
    return
  }
  lib.push({ name: entry.name, desc: entry.desc, type: grantSkillType.value, id: Date.now() })

  const { error } = await supabase
    .from('characters')
    .update({ skill_library: lib })
    .eq('id', grantSkillTargetId.value)
  if (error) {
    alert('发放失败：' + error.message)
  } else {
    alert(`已向 ${target.name} 的学库发放：${entry.name}`)
    grantSkillName.value = ''
    loadCharacters()
  }
}

const currentMission = ref(null)
const missionTitle = ref('')
const missionClient = ref('')
const missionLocation = ref('')
const missionType = ref('')
const missionSummary = ref('')  // 事件简述
const showMissionPanel = ref(false)
// page 增加 'book'
const bookList = ref([])
const editingBook = ref(null) // null=列表；对象=编辑中
const bookForm = ref({
  title: '',
  client: '',
  location: '',
  mission_type: '',
  summary: ''
})

const MAP_W = 10
const MAP_H = 10
const VIEW = 10
// 六边形（odd-r 水平布局）
function hexNeighbors(x, y) {
  // 奇行 / 偶行邻居偏移不同
  const odd = y % 2 !== 0
  const dirs = odd
    ? [[+1,0],[0,-1],[-1,-1],[-1,0],[-1,+1],[0,+1]]
    : [[+1,0],[+1,-1],[0,-1],[-1,0],[0,+1],[+1,+1]]
  return dirs.map(([dx, dy]) => ({ x: x + dx, y: y + dy }))
}

function hexDistance(a, b) {
  // 转换为立方坐标再算距离
  function toCube(x, y) {
    const q = x - Math.floor((y - (y & 1)) / 2)
    const r = y
    const s = -q - r
    return { q, r, s }
  }
  const A = toCube(a.x, a.y)
  const B = toCube(b.x, b.y)
  return Math.max(Math.abs(A.q - B.q), Math.abs(A.r - B.r), Math.abs(A.s - B.s))
}


const viewX = ref(0)
const viewY = ref(0)
const battleMap = ref(null)
const editorMode = ref('')  // 'obstacle' | 'playerSpawn' | 'enemySpawn' | ''
const battleTokens = ref([])
const selectedTokenId = ref('')
const skillPanelPage = ref(0) // 0=主动 1=被动 2=装备
const pendingMoveTokenId = ref('')
const addEnemyId = ref('')
const addPlayerId = ref('')
const tokenStatIndex = ref({})
const STAT_CYCLE = ['hp', 'atk', 'def', 'shd']
const diceLogs = ref([])
const customDice = ref('1d6')

const phantasmList = ref([])
const bookPhantasms = ref([])      // 本战役已选用（带图鉴信息）
const missionPhantasms = ref([])
const editingPhantasm = ref(null)  // 正在编辑的图鉴对象，null=列表
const showPhantasmLib = ref(false)

function emptyPhantasmForm() {
  return {
    name: '',
    category: '常规',
    hp: 0, atk: 0, spd: 0, def: 0, res: 0,
    eva: 0, attack_range: 0, move_range: 0,
    active_skills: [{ name: '', desc: '', cost: 0 }],
    passive_skills: [{ name: '', desc: '' }],
    token_url: '',
    notes: ''
  }
}
const phantasmForm = ref(emptyPhantasmForm())

const bookMaps = ref([])
const editingBookMap = ref(null)
const availableBookMaps = ref([])
const selectedBookMapId = ref('')
const showMapSelect = ref(false)
const bookMapForm = ref({ name: '', width: 10, height: 10, notes: '', tokens: [] })
const bookMapEditorMode = ref('')
const bookMapSelectedCell = ref(null)

async function loadBookMaps() {
  bookMaps.value = []
  if (!editingBook.value?.id) return
  const { data } = await supabase
    .from('book_maps')
    .select('*')
    .eq('book_id', editingBook.value.id)
    .order('created_at')
  bookMaps.value = data || []
}

function startNewBookMap() {
  bookMapForm.value = { name: '', width: 10, height: 10, notes: '', tokens: [] }
  bookMapEditorMode.value = ''
  editingBookMap.value = {}
}

async function saveBookMap() {
  if (!editingBook.value?.id || !bookMapForm.value.name) {
    alert('请先保存事件，并填写地图名')
    return
  }
  const payload = {
    book_id: editingBook.value.id,
    name: bookMapForm.value.name,
    width: Number(bookMapForm.value.width) || 10,
    height: Number(bookMapForm.value.height) || 10,
    notes: bookMapForm.value.notes || '',
    tokens: bookMapForm.value.tokens || []
  }
  const { error } = editingBookMap.value.id
    ? await supabase.from('book_maps').update(payload).eq('id', editingBookMap.value.id)
    : await supabase.from('book_maps').insert(payload)
  if (error) alert('保存地图失败：' + error.message)
  else {
    editingBookMap.value = null
    await loadBookMaps()
  }
}

async function deleteBookMap(m) {
  if (!confirm('删除地图「' + m.name + '」？')) return
  await supabase.from('book_maps').delete().eq('id', m.id)
  await loadBookMaps()
}

function bookMapTokenAt(x, y) {
  return (bookMapForm.value.tokens || []).find(t => t.x === x && t.y === y)
}

function placeBookMapToken(x, y) {
  const mode = bookMapEditorMode.value
  if (!mode) return
  const tokens = bookMapForm.value.tokens || []
  const existing = tokens.findIndex(t => t.x === x && t.y === y)
  if (existing >= 0) {
    tokens.splice(existing, 1)
    bookMapForm.value.tokens = [...tokens]
    return
  }
  let kind = ''
  let label = ''
  if (mode === 'obstacle') { kind = 'obstacle'; label = prompt('障碍名称') || '障' }
  else if (mode === 'summon') { kind = 'summon'; label = prompt('召唤物名称') || '召唤' }
  else if (mode === 'playerSpawn') { kind = 'playerSpawn'; label = 'P' }
  else if (mode === 'enemySpawn') { kind = 'enemySpawn'; label = 'E' }
  else return
  tokens.push({ kind, label, x, y })
  bookMapForm.value.tokens = [...tokens]
}

const bookNodes = ref([])          // 编辑记录簿时
const missionNodes = ref([])       // 本局
const currentMissionNode = ref(null)
const displayMissionNode = computed(() => {
  const n = currentMissionNode.value
  if (!n) return null
  // GM 看真实内容；玩家看公开节点，隐藏节点显示未知区域
  if (!isGM.value && n.visible_to_players === false) {
    return {
      name: '未知区域',
      description: '（此处尚未对调查员开放）',
      image_url: ''
    }
  }
  const parsed = parseShopFromDescription(n.description || '')
  return {
    ...n,
    description: parsed.description,
    node_type: n.node_type || parsed.node_type,
    shop_items: (n.shop_items && n.shop_items.length) ? n.shop_items : parsed.shop_items
  }
})

const nodeForm = ref({
  name: '',
  description: '',
  image_url: '',
  visible_to_players: true,
  parent_id: null,
  node_type: 'normal',
  shop_items: []
})
const editingNodeId = ref(null)

function getBookNodeDepth(nodeId, nodes) {
  let depth = 1
  let cur = nodes.find(n => n.id === nodeId)
  while (cur && cur.parent_id) {
    depth++
    cur = nodes.find(n => n.id === cur.parent_id)
    if (depth > 10) break
  }
  return depth
}

function resetNodeForm(parentId = null) {
  editingNodeId.value = null
  nodeForm.value = {
    name: '',
    description: '',
    image_url: '',
    visible_to_players: true,
    parent_id: parentId,
    sort_order: 0,
    node_type: 'normal',
    shop_items: []
  }
}

function beginEditNode(n) {
  editingNodeId.value = n.id
  const parsed = parseShopFromDescription(n.description || '')
  nodeForm.value = {
    name: n.name || '',
    description: parsed.description,
    image_url: n.image_url || '',
    visible_to_players: n.visible_to_players !== false,
    parent_id: n.parent_id || null,
    sort_order: n.sort_order || 0,
    node_type: n.node_type || parsed.node_type || 'normal',
    shop_items: Array.isArray(n.shop_items) && n.shop_items.length ? n.shop_items : (parsed.shop_items || [])
  }
}

function beginAddChild(n) {
  resetNodeForm(n.id)
}

function beginAddRoot() {
  resetNodeForm(null)
}

function nodeDepthLabel(n) {
  return getBookNodeDepth(n.id, bookNodes.value)
}

function parentName(n) {
  if (!n.parent_id) return '顶层'
  const p = bookNodes.value.find(x => x.id === n.parent_id)
  return p ? ('子级 ← ' + p.name) : '子级'
}

async function loadBookList() {
  const { data, error } = await supabase
    .from('campaign_book')
    .select('*')
    .order('updated_at', { ascending: false })
  if (!error) bookList.value = data || []
}

function ensureSkillArrays(p) {
  const active_skills = Array.isArray(p.active_skills) && p.active_skills.length
    ? p.active_skills
    : (Array.isArray(p.skills) && p.skills.length ? p.skills : [{ name: '', desc: '', cost: 0 }])
  const passive_skills = Array.isArray(p.passive_skills) && p.passive_skills.length
    ? p.passive_skills
    : [{ name: '', desc: '' }]
  return {
    ...p,
    active_skills,
    passive_skills,
    eva: p.eva || 0,
    attack_range: p.attack_range || 0,
    move_range: p.move_range || 0
  }
}

async function loadPhantasmList() {
  const { data, error } = await supabase
    .from('phantasms')
    .select('*')
    .order('category')
    .order('name')
  if (!error) phantasmList.value = (data || []).map(ensureSkillArrays)
}

async function loadBookPhantasms(bookId) {
  bookPhantasms.value = []
  if (!bookId) return
  const { data, error } = await supabase
    .from('book_phantasms')
    .select('id, phantasm_id, phantasms(*)')
    .eq('book_id', bookId)
  if (error) {
    console.error(error)
    return
  }
  bookPhantasms.value = (data || []).map(row => ({
    linkId: row.id,
    ...ensureSkillArrays(row.phantasms || { name: '未知', category: '常规' })
  }))
}

function startNewPhantasm() {
  editingPhantasm.value = { id: null }
  phantasmForm.value = emptyPhantasmForm()
}

function editPhantasmItem(p) {
  editingPhantasm.value = p
  phantasmForm.value = ensureSkillArrays({
    name: p.name || '',
    category: p.category || '常规',
    hp: p.hp || 0, atk: p.atk || 0, spd: p.spd || 0,
    def: p.def || 0, res: p.res || 0,
    eva: p.eva || 0,
    attack_range: p.attack_range || 0,
    move_range: p.move_range || 0,
    active_skills: p.active_skills || p.skills,
    passive_skills: p.passive_skills,
    token_url: p.token_url || '',
    notes: p.notes || ''
  })
}

function addActiveSkill() {
  if (!phantasmForm.value.active_skills) phantasmForm.value.active_skills = []
  phantasmForm.value.active_skills.push({ name: '', desc: '', cost: 0 })
}
function removeActiveSkill(i) {
  if (!phantasmForm.value.active_skills || phantasmForm.value.active_skills.length <= 1) return
  phantasmForm.value.active_skills.splice(i, 1)
}
function addPassiveSkill() {
  if (!phantasmForm.value.passive_skills) phantasmForm.value.passive_skills = []
  phantasmForm.value.passive_skills.push({ name: '', desc: '' })
}
function removePassiveSkill(i) {
  if (!phantasmForm.value.passive_skills || phantasmForm.value.passive_skills.length <= 1) return
  phantasmForm.value.passive_skills.splice(i, 1)
}

async function savePhantasmItem() {
  const name = (phantasmForm.value.name || '').trim()
  if (!name) {
    alert('请输入空想种名称')
    return
  }
  const f = phantasmForm.value
  const payload = {
    name,
    category: f.category || '常规',
    hp: Number(f.hp) || 0,
    atk: Number(f.atk) || 0,
    spd: Number(f.spd) || 0,
    def: Number(f.def) || 0,
    res: Number(f.res) || 0,

    active_skills: f.active_skills || [],
    passive_skills: f.passive_skills || [],
    eva: Number(f.eva) || 0,
    attack_range: Number(f.attack_range) || 0,
    move_range: Number(f.move_range) || 0,
    skills: f.active_skills || [],
    token_url: f.token_url || '',
    notes: f.notes || '',
    updated_at: new Date().toISOString()
  }
  if (editingPhantasm.value?.id) {
    const { error } = await supabase.from('phantasms').update(payload).eq('id', editingPhantasm.value.id)
    if (error) return alert('保存失败：' + error.message)
  } else {
    const { error } = await supabase.from('phantasms').insert(payload)
    if (error) return alert('创建失败：' + error.message)
  }
  editingPhantasm.value = null
  await loadPhantasmList()
  if (editingBook.value?.id) await loadBookPhantasms(editingBook.value.id)
  alert('空想种已保存到图鉴')
}

async function deletePhantasmItem(p) {
  if (!confirm('删除图鉴中的「' + p.name + '」？已开本局的副本不会删除。')) return
  const { error } = await supabase.from('phantasms').delete().eq('id', p.id)
  if (error) alert('删除失败：' + error.message)
  else {
    await loadPhantasmList()
    if (editingBook.value?.id) await loadBookPhantasms(editingBook.value.id)
  }
}

async function addPhantasmToBook(phantasmId) {
  if (!editingBook.value?.id) {
    alert('请先保存战役，再选用空想种')
    return
  }
  const { error } = await supabase.from('book_phantasms').insert({
    book_id: editingBook.value.id,
    phantasm_id: phantasmId
  })
  if (error) return alert('添加失败：' + error.message)
  await loadBookPhantasms(editingBook.value.id)
}

async function removePhantasmFromBook(linkId) {
  const { error } = await supabase.from('book_phantasms').delete().eq('id', linkId)
  if (error) return alert('移除失败：' + error.message)
  await loadBookPhantasms(editingBook.value.id)
}

function phantasmsByCategory(list, cat) {
  return (list || []).filter(p => p.category === cat)
}

async function loadMissionPhantasms() {
  missionPhantasms.value = []
  if (!currentMission.value?.id) return
  const { data, error } = await supabase
    .from('mission_phantasms')
    .select('*')
    .eq('mission_id', currentMission.value.id)
    .order('category')
  if (!error) missionPhantasms.value = data || []
}

function clampView() {
  viewX.value = Math.max(0, Math.min(MAP_W - VIEW, viewX.value))
  viewY.value = Math.max(0, Math.min(MAP_H - VIEW, viewY.value))
}

function tokenAt(x, y) {
  return battleTokens.value.find(t => t.x === x && t.y === y)
}

function canMoveToken(t) {
  if (!t) return false
  if (isGM.value) return true
  if (t.kind !== 'player') return false
  const ch = characters.value.find(c => c.id === t.ref_id)
  return !!(ch && ch.name === myCharacterName.value)
}

function canEditHp(t) {
  if (!t) return false
  if (isGM.value) return true
  if (t.kind !== 'player') return false
  const ch = characters.value.find(c => c.id === t.ref_id)
  return !!(ch && ch.name === myCharacterName.value)
}

function getTokenSource(t) {
  if (!t) return null
  if (t.kind === 'player') return characters.value.find(c => c.id === t.ref_id) || null
  return missionPhantasms.value.find(p => p.id === t.ref_id) || null
}

function tokenDisplayName(t) {
  const src = getTokenSource(t)
  if (t?.kind === 'player') return src?.name || t.label
  return src?.name || t.label
}

function tokenStatKey(t) {
  return STAT_CYCLE[tokenStatIndex.value[t.id] || 0]
}

function cycleTokenStat(t, dir) {
  const cur = tokenStatIndex.value[t.id] || 0
  tokenStatIndex.value = { ...tokenStatIndex.value, [t.id]: (cur + dir + 4) % 4 }
}

function tokenStatValue(t, key) {
  const src = getTokenSource(t)
  if (!src) return 0
  if (key === 'hp') {
    if (t.kind === 'player') return src.hp_current ?? src.hp_max ?? 0
    return src.hp_current ?? src.hp ?? 0
  }
  if (key === 'atk') return src.atk ?? 0
  if (key === 'def') return src.def ?? 0
  if (key === 'shd') return src.shd ?? 0
  if (key === 'res') return src.res ?? 0
  if (key === 'eva') return src.eva ?? 0
  return 0
}

async function loadDiceLogs() {
  diceLogs.value = []
  if (!currentSession.value?.id) return
  const { data } = await supabase
    .from('dice_logs')
    .select('*')
    .eq('session_id', currentSession.value.id)
    .order('created_at', { ascending: false })
    .limit(20)
  diceLogs.value = data || []
}

function parseDiceFormula(raw) {
  const s = String(raw || '').trim().toLowerCase().replace(/\s/g, '')
  const m = s.match(/^(\d+)d(\d+)([+-]\d+)?$/)
  if (!m) return null
  const n = Number(m[1])
  const sides = Number(m[2])
  const mod = m[3] ? Number(m[3]) : 0
  if (n < 1 || n > 20 || sides < 2 || sides > 1000) return null
  return { n, sides, mod, formula: s }
}

function rollLocal(parsed) {
  const parts = []
  let sum = 0
  for (let i = 0; i < parsed.n; i++) {
    const r = 1 + Math.floor(Math.random() * parsed.sides)
    parts.push(r)
    sum += r
  }
  return { result: sum + parsed.mod, detail: parts.join('+') + (parsed.mod ? (parsed.mod > 0 ? '+' + parsed.mod : String(parsed.mod)) : '') }
}

async function rollDice(formula) {
  if (!currentSession.value?.id) {
    alert('请先进入房间')
    return
  }
  const parsed = parseDiceFormula(formula)
  if (!parsed) {
    alert('格式不对，请用 1d20 或 2d6+1')
    return
  }
  const rolled = rollLocal(parsed)
  const roller = isGM.value ? 'GM' : (myCharacterName.value || '玩家')
  const { error } = await supabase.from('dice_logs').insert({
    session_id: currentSession.value.id,
    roller_name: roller,
    formula: parsed.formula,
    result: rolled.result,
    detail: rolled.detail
  })
  if (error) alert('掷骰失败：' + error.message)
  else await loadDiceLogs()
}

const availableBattleMaps = ref([])
const selectedMapId = ref('')

async function loadAvailableBattleMaps() {
  availableBattleMaps.value = []
  const results = []

  // 1. 当前任务已生成的战斗地图
  if (currentMission.value?.id) {
    const { data: battle } = await supabase
      .from('battle_maps')
      .select('id, name, created_at')
      .eq('mission_id', currentMission.value.id)
      .order('created_at', { ascending: true })
    if (battle) {
      results.push(...battle.map(m => ({ ...m, source: 'battle', label: m.name || '战斗地图' })))
    }
  }

  // 2. 事件簿里的预置地图（book_maps）
  if (currentMission.value?.source_book_id) {
    const { data: book } = await supabase
      .from('book_maps')
      .select('id, name')
      .eq('book_id', currentMission.value.source_book_id)
    if (book) {
      results.push(...book.map(m => ({ ...m, source: 'book', label: (m.name || '预置地图') + '（事件簿）' })))
    }
  }

  availableBattleMaps.value = results
  if (!results.length) {
    alert('没有找到可用地图。请确认事件簿已布置地图，或当前任务已开启。')
  }
}

async function loadBattleMapById(mapId) {
  battleMap.value = null
  battleTokens.value = []
  if (!mapId) return

  const selected = availableBattleMaps.value.find(m => m.id === mapId)
  if (!selected) return

  // 如果是事件簿地图，先转成战斗地图
  if (selected.source === 'book') {
    await createBattleFromBookMap(selected)
    return
  }

  // 普通战斗地图
  const { data: map } = await supabase
    .from('battle_maps')
    .select('*')
    .eq('id', mapId)
    .single()
  battleMap.value = map || null
  if (!battleMap.value) return
  const { data: tokens } = await supabase
    .from('battle_tokens')
    .select('*')
    .eq('map_id', battleMap.value.id)
  battleTokens.value = tokens || []
}

async function loadBattleMap() {
  battleMap.value = null
  battleTokens.value = []
  if (!currentMission.value?.id) return
  const { data: maps } = await supabase
    .from('battle_maps')
    .select('*')
    .eq('mission_id', currentMission.value.id)
    .order('created_at', { ascending: true })
    .limit(1)
  battleMap.value = maps?.[0] || null
  if (!battleMap.value) return
  const { data: tokens } = await supabase
    .from('battle_tokens')
    .select('*')
    .eq('map_id', battleMap.value.id)
  battleTokens.value = tokens || []
}

function nextEnemyLabel(category) {
  if (category === 'Boss') {
    const n = battleTokens.value.filter(t => t.kind === 'enemy' && String(t.label).startsWith('BOSS')).length
    return n === 0 ? 'BOSS' : 'BOSS' + (n + 1)
  }
  const n = battleTokens.value.filter(t => t.kind === 'enemy' && String(t.label).startsWith('E')).length
  return 'E' + (n + 1)
}

function emptyCellNear(sx, sy) {
  for (let y = sy; y < MAP_H; y++) {
    for (let x = sx; x < MAP_W; x++) {
      if (!tokenAt(x, y)) return { x, y }
    }
  }
  for (let y = 0; y < MAP_H; y++) {
    for (let x = 0; x < MAP_W; x++) {
      if (!tokenAt(x, y)) return { x, y }
    }
  }
  return null
}

async function addEnemyToMap() {
  if (!isGM.value) return
  if (!battleMap.value?.id) {
    alert('地图还没建好')
    return
  }
  const p = missionPhantasms.value.find(i => i.id === addEnemyId.value)
  if (!p) {
    alert('请选择要添加的空想种')
    return
  }
  const pos = emptyCellNear(viewX.value + 4, viewY.value + 4)
  if (!pos) {
    alert('没有空位')
    return
  }
  const { error } = await supabase.from('battle_tokens').insert({
    map_id: battleMap.value.id,
    kind: 'enemy',
    ref_id: p.id,
    label: nextEnemyLabel(p.category),
    x: pos.x,
    y: pos.y
  })
  if (error) alert('添加失败：' + error.message)
  else {
    addEnemyId.value = ''
    await loadBattleMap()
  }
}

async function addPlayerToMap() {
  if (!isGM.value) return
  if (!battleMap.value?.id) {
    alert('地图还没建好')
    return
  }
  const c = characters.value.find(i => i.id === addPlayerId.value)
  if (!c) {
    alert('请选择要添加的角色')
    return
  }
  const pos = emptyCellNear(viewX.value + 4, viewY.value + 4)
  if (!pos) {
    alert('没有空位')
    return
  }
  const { error } = await supabase.from('battle_tokens').insert({
    map_id: battleMap.value.id,
    kind: 'player',
    ref_id: c.id,
    label: c.name,
    x: pos.x,
    y: pos.y
  })
  if (error) alert('添加失败：' + error.message)
  else {
    addPlayerId.value = ''
    await loadBattleMap()
  }
}

async function toggleSkillVisible(t) {
  const next = !t.skills_visible
  const { error } = await supabase.from('battle_tokens').update({ skills_visible: next }).eq('id', t.id)
  if (error) alert('设置失败：' + error.message)
  else await loadBattleMap()
}

async function renameToken(t) {
  const name = prompt('新名称', t.label || '')
  if (name === null) return
  const { error } = await supabase.from('battle_tokens').update({ label: name || '未命名' }).eq('id', t.id)
  if (error) alert('改名失败：' + error.message)
  else await loadBattleMap()
}

async function removeToken(t) {
  if (!isGM.value) return
  if (!confirm('从地图上移除 ' + t.label + '？')) return
  const { error } = await supabase.from('battle_tokens').delete().eq('id', t.id)
  if (error) alert(error.message)
  else {
    selectedTokenId.value = ''
    await loadBattleMap()
  }
}

async function convertSpawnsToTokens() {
  if (!battleMap.value?.id) return
  const spawns = battleTokens.value.filter(t => t.kind === 'playerSpawn')
  if (!spawns.length) return
  const players = [...characters.value].sort((a, b) => String(a.name).localeCompare(b.name))
  for (let i = 0; i < Math.min(spawns.length, players.length); i++) {
    const spawn = spawns[i]
    const ch = players[i]
    await supabase.from('battle_tokens').update({
      kind: 'player',
      ref_id: ch.id,
      label: ch.name
    }).eq('id', spawn.id)
  }
  await loadBattleMap()
}

async function loadAvailableBookMaps() {
  availableBookMaps.value = []
  if (!currentMission.value?.source_book_id) return
  const { data } = await supabase
    .from('book_maps')
    .select('*')
    .eq('book_id', currentMission.value.source_book_id)
  availableBookMaps.value = data || []
}

async function createBattleFromBookMap(bookMap) {
  if (!currentMission.value?.id) return null
  const { data: map, error: mapErr } = await supabase
    .from('battle_maps')
    .insert({
      mission_id: currentMission.value.id,
      name: bookMap.name || '战斗地图',
      width: bookMap.width || MAP_W,
      height: bookMap.height || MAP_H
    })
    .select()
    .single()
  if (mapErr) {
    alert('创建战斗地图失败：' + mapErr.message)
    return null
  }
  const srcTokens = bookMap.tokens || []
  if (srcTokens.length) {
    const inserts = srcTokens.map(t => ({
      map_id: map.id,
      kind: t.kind,
      label: t.label || '',
      x: t.x,
      y: t.y,
      ref_id: null
    }))
    await supabase.from('battle_tokens').insert(inserts)
  }
  await supabase.from('missions').update({ current_battle_map_id: map.id }).eq('id', currentMission.value.id)
  await loadBattleMap()
  return battleMap.value
}

async function ensureBattleSetup() {
  if (!currentMission.value?.id) {
    alert('请先开启神秘事件')
    return null
  }
  await loadMissionPhantasms()
  await loadCharacters()
  await loadBattleMap()
  if (battleMap.value) return battleMap.value

  const { data: map, error: mapErr } = await supabase
    .from('battle_maps')
    .insert({
      mission_id: currentMission.value.id,
      name: '战斗地图',
      width: MAP_W,
      height: MAP_H
    })
    .select()
    .single()
  if (mapErr) {
    alert('创建战斗地图失败：' + mapErr.message)
    return null
  }

  const tokens = []
  const players = [...characters.value].sort((a, b) => String(a.name).localeCompare(b.name))
  players.forEach((ch, i) => {
    tokens.push({
      map_id: map.id,
      kind: 'player',
      ref_id: ch.id,
      label: 'P' + (i + 1),
      x: 2 + (i % 8),
      y: 2 + Math.floor(i / 8)
    })
  })
  if (tokens.length) {
    const { error } = await supabase.from('battle_tokens').insert(tokens)
    if (error) alert('生成 token 失败：' + error.message)
  }

  await supabase
    .from('missions')
    .update({ current_battle_map_id: map.id })
    .eq('id', currentMission.value.id)

  await loadBattleMap()
  return battleMap.value
}

async function enterBattle() {
  await loadAvailableBattleMaps()
  await loadBattleMap()
  if (battleMap.value) {
    const hasPlayers = battleTokens.value.some(t => t.kind === 'player')
    if (!hasPlayers) await convertSpawnsToTokens()
    await supabase.from('missions').update({ show_battle: true }).eq('id', currentMission.value.id)
    currentMission.value.show_battle = true
    viewX.value = 0
    viewY.value = 0
    page.value = 'battle'
    loadDiceLogs()
    return
  }
  if (!isGM.value) {
    alert('等待 GM 选择地图')
    return
  }
  await loadAvailableBookMaps()
  showMapSelect.value = true
}

async function confirmMapSelect() {
  if (selectedBookMapId.value) {
    const bm = availableBookMaps.value.find(m => m.id === selectedBookMapId.value)
    if (bm) await createBattleFromBookMap(bm)
  } else {
    await ensureBattleSetup()
  }
  showMapSelect.value = false
  selectedBookMapId.value = ''
  if (battleMap.value) {
    const hasPlayers = battleTokens.value.some(t => t.kind === 'player')
    if (!hasPlayers) await convertSpawnsToTokens()
    await supabase.from('missions').update({ show_battle: true }).eq('id', currentMission.value.id)
    currentMission.value.show_battle = true
    viewX.value = 0
    viewY.value = 0
    page.value = 'battle'
    loadDiceLogs()
  }
}

async function exitBattle() {
  if (currentMission.value?.id) {
    await supabase.from('missions').update({ show_battle: false }).eq('id', currentMission.value.id)
    currentMission.value.show_battle = false
  }
  page.value = 'lobby'
}

function onCellClick(x, y) {
  if (editorMode.value && isGM.value && battleMap.value?.id) {
    placeEditorItem(x, y)
    return
  }
  if (pendingMoveTokenId.value) {
    const t = battleTokens.value.find(i => i.id === pendingMoveTokenId.value)
    if (t) moveTokenTo(t, x, y)
    pendingMoveTokenId.value = ''
    return
  }
  const t = tokenAt(x, y)
  selectedTokenId.value = t ? t.id : ''
}

async function placeEditorItem(x, y) {
  if (!battleMap.value?.id) return
  const mode = editorMode.value
  let kind = ''
  let label = ''
  if (mode === 'obstacle') {
    kind = 'obstacle'
    label = prompt('障碍物名称（可留空）') || '障'
  } else if (mode === 'summon') {
    kind = 'summon'
    label = prompt('召唤物名称（可留空）') || '召唤'
  } else if (mode === 'playerSpawn') { kind = 'playerSpawn'; label = 'P' }
  else if (mode === 'enemySpawn') { kind = 'enemySpawn'; label = 'E' }
  else return
  const existing = tokenAt(x, y)
  if (existing) {
    await supabase.from('battle_tokens').delete().eq('id', existing.id)
  } else {
    await supabase.from('battle_tokens').insert({
      map_id: battleMap.value.id,
      kind,
      ref_id: null,
      label,
      x, y
    })
  }
  await loadBattleMap()
}

function beginMove(t) {
  if (!canMoveToken(t)) {
    alert('不能移动这个 token')
    return
  }
  pendingMoveTokenId.value = t.id
  selectedTokenId.value = t.id
}

async function moveTokenTo(t, x, y) {
  if (!canMoveToken(t)) return
  if (x < 0 || y < 0 || x >= MAP_W || y >= MAP_H) return
  if (tokenAt(x, y) && tokenAt(x, y).id !== t.id) {
    alert('该格已有单位')
    return
  }
  // 六边形距离检查（默认移动距离 4）
  const dist = hexDistance({ x: t.x, y: t.y }, { x, y })
  if (dist > 4) {
    alert('超出移动距离（最大 4 格）')
    return
  }
  const { error } = await supabase.from('battle_tokens').update({ x, y }).eq('id', t.id)
  if (error) alert('移动失败：' + error.message)
  else await loadBattleMap()
}

async function updateTokenHp(t, value) {
  await updateTokenStat(t, 'hp_current', value)
}

async function updateTokenStat(t, key, value) {
  if (!canEditHp(t)) {
    alert('不能修改这个单位')
    return
  }
  const num = Number(value)
  if (Number.isNaN(num)) return
  const payload = { [key]: num }
  if (t.kind === 'player') {
    const { error } = await supabase.from('characters').update(payload).eq('id', t.ref_id)
    if (error) alert(error.message)
    else await loadCharacters()
  } else {
    const { error } = await supabase.from('mission_phantasms').update(payload).eq('id', t.ref_id)
    if (error) alert(error.message)
    else await loadMissionPhantasms()
  }
}

const selectedToken = computed(() => battleTokens.value.find(t => t.id === selectedTokenId.value) || null)

function openBook() {
  editingBook.value = null
  page.value = 'book'
  loadBookList()
  loadPhantasmList()
}

function startNewBook() {
  editingBook.value = { id: null }
  bookForm.value = {
    title: '',
    client: '',
    location: '',
    mission_type: '',
    summary: ''
  }
  bookNodes.value = []
  editingNodeId.value = null
  nodeForm.value = {
    name: '',
    description: '',
    image_url: '',
    visible_to_players: true,
    parent_id: null
  }
}

function editBookItem(item) {
  editingBook.value = item
  bookForm.value = {
    title: item.title || '',
    client: item.client || '',
    location: item.location || '',
    mission_type: item.mission_type || '',
    summary: item.summary || ''
  }
  loadBookNodes(item.id)
  loadPhantasmList()
  loadBookPhantasms(item.id)
  loadBookMaps()
}

async function loadBookNodes(bookId) {
  if (!bookId) {
    bookNodes.value = []
    return
  }
  const { data, error } = await supabase
    .from('book_map_nodes')
    .select('*')
    .eq('book_id', bookId)
    .order('sort_order')
  if (error) {
    console.error(error)
    bookNodes.value = []
    return
  }
  bookNodes.value = data || []
}

function parseShopFromDescription(desc) {
  const marker = '\n---SHOP---\n'
  const idx = (desc || '').indexOf(marker)
  if (idx < 0) return { description: desc || '', node_type: 'normal', shop_items: [] }
  try {
    const shop = JSON.parse(desc.slice(idx + marker.length))
    return { description: desc.slice(0, idx), node_type: 'shop', shop_items: shop.items || [] }
  } catch {
    return { description: desc || '', node_type: 'normal', shop_items: [] }
  }
}
function packShopDescription(form) {
  const base = (form.description || '').replace(/\n---SHOP---\n[\s\S]*$/, '')
  if (form.node_type !== 'shop') return base
  return base + '\n---SHOP---\n' + JSON.stringify({ items: form.shop_items || [] })
}
async function saveBookNode(bookId) {
  if (!bookId) {
    alert('请先保存事件，再添加节点')
    return
  }
  const name = (nodeForm.value.name || '').trim()
  if (!name) {
    alert('请输入节点名称')
    return
  }
  if (nodeForm.value.parent_id) {
    const d = getBookNodeDepth(nodeForm.value.parent_id, bookNodes.value)
    if (d >= 4) {
      alert('最多 4 层节点，无法再添加子节点')
      return
    }
  }

  const packed = packShopDescription(nodeForm.value)
  const payload = {
    book_id: bookId,
    parent_id: nodeForm.value.parent_id || null,
    name,
    description: packed,
    image_url: nodeForm.value.image_url || '',
    visible_to_players: nodeForm.value.visible_to_players !== false,
    sort_order: nodeForm.value.sort_order || 0
  }

  if (editingNodeId.value) {
    const { error } = await supabase
      .from('book_map_nodes')
      .update(payload)
      .eq('id', editingNodeId.value)
    if (error) {
      alert('保存失败：' + error.message)
      return
    }
  } else {
    const { error } = await supabase
      .from('book_map_nodes')
      .insert(payload)
    if (error) {
      alert('创建失败：' + error.message)
      return
    }
  }

  await loadBookNodes(bookId)
  resetNodeForm(null)
  alert('节点已保存')
}

async function deleteBookNode(node) {
  if (!node?.id) return
  if (!confirm('删除节点「' + node.name + '」及其子节点？')) return
  const { error } = await supabase
    .from('book_map_nodes')
    .delete()
    .eq('id', node.id)
  if (error) {
    alert('删除失败：' + error.message)
    return
  }
  if (editingBook.value?.id) {
    await loadBookNodes(editingBook.value.id)
  }
}

async function saveBookItem() {
  const title = (bookForm.value.title || '').trim()
  if (!title) {
    alert('请输入事件标题')
    return
  }
  const payload = {
    title,
    client: bookForm.value.client || '',
    location: bookForm.value.location || '',
    mission_type: bookForm.value.mission_type || '',
    summary: bookForm.value.summary || '',
    updated_at: new Date().toISOString()
  }

  if (editingBook.value?.id) {
    const { error } = await supabase
      .from('campaign_book')
      .update(payload)
      .eq('id', editingBook.value.id)
    if (error) {
      alert('保存失败：' + error.message)
      return
    }
    alert('已保存到记录簿')
    await loadBookList()
    // 保持编辑，方便继续加节点
    loadBookNodes(editingBook.value.id)
  } else {
    const { data, error } = await supabase
      .from('campaign_book')
      .insert(payload)
      .select()
      .single()
    if (error) {
      alert('创建失败：' + error.message)
      return
    }
    alert('已保存到记录簿，可继续添加地图节点')
    editingBook.value = data
    await loadBookList()
    loadBookNodes(data.id)
  }
}

async function deleteBookItem(item) {
  if (!confirm('确认删除「' + item.title + '」？此操作不删除已在房间内开打的副本。')) return
  const { error } = await supabase.from('campaign_book').delete().eq('id', item.id)
  if (error) alert('删除失败：' + error.message)
  else loadBookList()
}

async function startMissionFromBook(bookId) {
  if (!isGM.value) {
    alert('只有 GM 可以选择战役')
    return
  }
  if (!currentSession.value) {
    alert('请先进入房间')
    return
  }
  if (currentSession.value.current_mission_id) {
    alert('当前已有进行中的事件，请先结束本局')
    return
  }

  const book = bookList.value.find(b => b.id === bookId)
  if (!book) {
    alert('找不到该记录')
    return
  }

  const { data, error } = await supabase
    .from('missions')
    .insert({
      session_id: currentSession.value.id,
      source_book_id: book.id,
      title: book.title,
      client: book.client || '',
      location: book.location || '',
      mission_type: book.mission_type || '',
      summary: book.summary || '',
      status: 'active'
    })
    .select()
    .single()

  if (error || !data) {
    alert('开启失败：' + (error?.message || '未知错误'))
    return
  }

  // 复制地图节点
  const { data: srcNodes } = await supabase
    .from('book_map_nodes')
    .select('*')
    .eq('book_id', book.id)
    .order('sort_order')

  const { data: bookLinks } = await supabase
    .from('book_phantasms')
    .select('phantasm_id, phantasms(*)')
    .eq('book_id', book.id)

  for (const row of (bookLinks || [])) {
    const p = row.phantasms
    if (!p) continue
    await supabase.from('mission_phantasms').insert({
      mission_id: data.id,
      source_phantasm_id: p.id,
      name: p.name,
      category: p.category || '常规',
      hp: p.hp || 0,
      hp_current: p.hp || 0,
      atk: p.atk || 0,
      spd: p.spd || 0,
      def: p.def || 0,
      res: p.res || 0,
      eva: p.eva || 0,
      attack_range: p.attack_range || 0,
      move_range: p.move_range || 0,
      active_skills: p.active_skills || p.skills || [],
      passive_skills: p.passive_skills || [],
      eva: p.eva || 0,
      attack_range: p.attack_range || 0,
      move_range: p.move_range || 0,
      skills: p.active_skills || p.skills || [],
      boss_skills: p.boss_skills || [],
      token_url: p.token_url || '',
      notes: p.notes || ''
    })
  }

  const idMap = {}
  let remaining = [...(srcNodes || [])]
  let guard = 0
  while (remaining.length && guard < 20) {
    guard++
    const next = []
    for (const n of remaining) {
      if (n.parent_id && !idMap[n.parent_id]) {
        next.push(n)
        continue
      }
      const { data: created, error: nodeErr } = await supabase
        .from('mission_map_nodes')
        .insert({
          mission_id: data.id,
          parent_id: n.parent_id ? idMap[n.parent_id] : null,
          source_node_id: n.id,
          name: n.name,
          description: n.description || '',
          image_url: n.image_url || '',
          visible_to_players: n.visible_to_players !== false,
          sort_order: n.sort_order || 0
        })
        .select()
        .single()
      if (nodeErr) {
        console.error(nodeErr)
        continue
      }
      if (created) idMap[n.id] = created.id
    }
    remaining = next
  }

  // 默认当前节点：第一个顶层
  const roots = (srcNodes || []).filter(n => !n.parent_id)
  const firstRoot = roots[0]
  let currentNodeId = null
  if (firstRoot && idMap[firstRoot.id]) {
    currentNodeId = idMap[firstRoot.id]
    await supabase
      .from('missions')
      .update({ current_node_id: currentNodeId })
      .eq('id', data.id)
  }

  const { error: e2 } = await supabase
    .from('sessions')
    .update({ current_mission_id: data.id })
    .eq('id', currentSession.value.id)

  if (e2) {
    alert('绑定房间失败：' + e2.message)
    return
  }

  currentSession.value = {
    ...currentSession.value,
    current_mission_id: data.id
  }
  currentMission.value = {
    ...data,
    current_node_id: currentNodeId
  }
  saveSessionToLocal()
  await loadMissionNodes()
  alert('已从记录簿复制并开始本局')
  showMissionPanel.value = false
}

async function loadCurrentMission() {
  currentMission.value = null
  missionNodes.value = []
  currentMissionNode.value = null

  if (!currentSession.value?.id) return

  // 先从服务器刷新房间，拿到最新的 current_mission_id
  const { data: sessionRow } = await supabase
    .from('sessions')
    .select('id, current_mission_id, code, name, gm_password')
    .eq('id', currentSession.value.id)
    .maybeSingle()

  if (sessionRow) {
    currentSession.value = {
      ...currentSession.value,
      ...sessionRow
    }
  }

  let missionId = currentSession.value.current_mission_id

  // 兜底：按房间查进行中的 mission
  if (!missionId) {
    const { data: active } = await supabase
      .from('missions')
      .select('*')
      .eq('session_id', currentSession.value.id)
      .eq('status', 'active')
      .order('created_at', { ascending: false })
      .limit(1)
      .maybeSingle()

    if (active) {
      missionId = active.id
      currentMission.value = active
      currentSession.value = {
        ...currentSession.value,
        current_mission_id: active.id
      }
    }
  } else {
    const { data, error } = await supabase
      .from('missions')
      .select('*')
      .eq('id', missionId)
      .maybeSingle()

    if (error || !data) {
      currentMission.value = null
      return
    }
    currentMission.value = data
  }

  if (!currentMission.value) return

  await loadMissionNodes()
  await loadMissionPhantasms()
   await loadBattleMap()
   await loadDiceLogs()
}

async function debugMap() {
  await loadCurrentMission()
  alert(
    'mission=' + (currentMission.value?.id || '无') +
    '\n节点数=' + missionNodes.value.length +
    '\ncurrent_node_id=' + (currentMission.value?.current_node_id || '无') +
    '\n当前节点=' + (currentMissionNode.value?.name || '无')
  )
}

async function toggleMissionNodeVisibility(node) {
  if (!isGM.value || !node?.id) return
  const next = !node.visible_to_players
  const { error } = await supabase
    .from('mission_map_nodes')
    .update({ visible_to_players: next })
    .eq('id', node.id)
  if (error) {
    alert('更新失败：' + error.message)
    return
  }
  await loadMissionNodes()
}

/** 本局节点树（多根） */
const missionNodeTree = computed(() => {
  const list = missionNodes.value || []
  const byParent = {}
  list.forEach(n => {
    const key = n.parent_id ? n.parent_id : 'root'
    if (!byParent[key]) byParent[key] = []
    byParent[key].push(n)
  })
  Object.keys(byParent).forEach(k => {
    byParent[k].sort((a, b) => (a.sort_order || 0) - (b.sort_order || 0))
  })
  function build(parentKey, depth) {
    return (byParent[parentKey] || []).map(n => ({
      node: n,
      depth,
      children: build(n.id, depth + 1)
    }))
  }
  return build('root', 0)
})

const missionNodeFlat = computed(() => {
  const out = []
  function walk(items) {
    for (const item of items) {
      out.push({ node: item.node, depth: item.depth })
      if (item.children?.length) walk(item.children)
    }
  }
  walk(missionNodeTree.value)
  return out
})

/** 路径文案：总节点：子 - 孙 */
function missionNodePathLabel(node) {
  const list = missionNodes.value || []
  const names = [node.name]
  let cur = node
  while (cur.parent_id) {
    const p = list.find(x => x.id === cur.parent_id)
    if (!p) break
    names.unshift(p.name)
    cur = p
  }
  if (names.length === 1) return names[0]
  // 总节点：子节点 - 第二子节点
  return names[0] + '：' + names.slice(1).join(' - ')
}

async function loadMissionNodes() {
  missionNodes.value = []
  currentMissionNode.value = null
  if (!currentMission.value?.id) return

  const { data, error } = await supabase
    .from('mission_map_nodes')
    .select('*')
    .eq('mission_id', currentMission.value.id)
    .order('sort_order')

  if (error) {
    alert('加载地图节点失败：' + error.message)
    return
  }

  missionNodes.value = data || []
  if (!missionNodes.value.length) return

  const cid = currentMission.value.current_node_id
  let node = cid ? missionNodes.value.find(n => n.id === cid) : null
  if (!node) {
    node = missionNodes.value.find(n => !n.parent_id) || missionNodes.value[0]
  }
  currentMissionNode.value = node
}

async function setCurrentNode(nodeId) {
  if (!isGM.value || !currentMission.value) return
  const { error } = await supabase
    .from('missions')
    .update({ current_node_id: nodeId })
    .eq('id', currentMission.value.id)
  if (error) return alert(error.message)
  currentMission.value = { ...currentMission.value, current_node_id: nodeId }
  currentMissionNode.value = missionNodes.value.find(n => n.id === nodeId) || null
}

// 玩家看到的节点名列表
const visibleMissionNodes = computed(() => {
  if (isGM.value) return missionNodes.value
  return missionNodes.value.filter(n => n.visible_to_players)
})

async function createMission() {
  if (!isGM.value) {
    alert('只有 GM 可以创建神秘事件')
    return
  }
  const title = (missionTitle.value || '').trim()
  if (!title) {
    alert('请输入事件标题')
    return
  }
  if (currentSession.value.current_mission_id) {
    alert('当前已有进行中的事件，请先标记完成')
    return
  }

  const { data, error } = await supabase
    .from('missions')
    .insert({
      session_id: currentSession.value.id,
      title,
      client: missionClient.value || '',
      location: missionLocation.value || '',
      mission_type: missionType.value || '',
      summary: missionSummary.value || '',
     status: 'active'
    })
    .select()
    .single()

  if (error) {
    alert('创建失败：' + error.message)
    return
  }

  const { error: e2 } = await supabase
    .from('sessions')
    .update({ current_mission_id: data.id })
    .eq('id', currentSession.value.id)

  if (e2) {
    alert('绑定房间失败：' + e2.message)
    return
  }

  currentSession.value = { ...currentSession.value, current_mission_id: data.id }
  currentMission.value = data
  missionTitle.value = ''
  missionClient.value = ''
  missionLocation.value = ''
  missionType.value = ''
  missionSummary.value = ''
  showMissionPanel.value = false
  saveSessionToLocal()
  alert('神秘事件已创建')
}

async function updateMissionFields() {
  if (!isGM.value || !currentMission.value) return
  const { error } = await supabase
    .from('missions')
    .update({
      title: currentMission.value.title,
      client: currentMission.value.client || '',
      location: currentMission.value.location || '',
      mission_type: currentMission.value.mission_type || '',
      summary: currentMission.value.summary || ''
    })
    .eq('id', currentMission.value.id)
  if (error) alert('保存失败：' + error.message)
  else alert('已保存')
}

async function completeMission() {
  if (!isGM.value || !currentMission.value) return
  if (!confirm('确认完成当前神秘事件？完成后可创建新事件。')) return

  const id = currentMission.value.id
  await supabase
    .from('missions')
    .update({ status: 'completed', completed_at: new Date().toISOString() })
    .eq('id', id)

  await supabase
    .from('sessions')
    .update({ current_mission_id: null })
    .eq('id', currentSession.value.id)

  currentSession.value = { ...currentSession.value, current_mission_id: null }
  currentMission.value = null
  saveSessionToLocal()
  alert('事件已完成')
}

// 检定相关

const skillPointsTotal = ref(15)
const skillPointsUsed = computed(() => {
  if (!currentCharacter.value?.skills) return 0
  let used = 0
  for (const key in currentCharacter.value.skills) {
    if (key.startsWith('_')) continue
    const val = currentCharacter.value.skills[key] || 1
    used += Math.max(0, val - 1)
  }
  return used
})
const skillPointsLeft = computed(() => skillPointsTotal.value - skillPointsUsed.value)

function canIncreaseSkill(key) {
  if (!currentCharacter.value?.skills) return false
  const val = currentCharacter.value.skills[key] || 1
  if (val >= 5) return false  // creation cap
  if (val >= 13) return false  // absolute cap
  return skillPointsLeft.value > 0
}

function increaseSkill(key) {
  if (!canIncreaseSkill(key)) return
  currentCharacter.value.skills[key] = (currentCharacter.value.skills[key] || 1) + 1
}

function decreaseSkill(key) {
  if (!currentCharacter.value?.skills) return
  const val = currentCharacter.value.skills[key] || 1
  if (val <= 1) return
  currentCharacter.value.skills[key] = val - 1
}

const skillsExpanded = ref(false)

const passiveSkillList = {
  I: [
    { name: '学院派', desc: 'ATK+5 HP+5 DEF+3 RES+3' },
    { name: '鲁莽射击', desc: '使用枪械攻击时每次将消耗双倍子弹，同时每次射击时获得一次优势' },
    { name: '练金术I', desc: '战斗中获得的PP+10%' },
    { name: '深呼吸', desc: '遭受异常状态时将会回复10%的HP。' },
    { name: '重型装备爱好者', desc: '使用重型武器时总伤害+6。重型枪械现在可以进行近战攻击，距离0格，伤害为射击的一半' },
    { name: '奸商', desc: '在任意商店购物时享有9折优惠，若1d12≥8则提升至8折优惠' },
    { name: '过劳', desc: '现在在剩余施法点不足以使用需求更多的魔术时，可以正常使用。' },
    { name: '训练', desc: '每次长休时可以选择通过锻炼永久+1ATK' },
    { name: '应战号应', desc: '复数敌人同时以你为目标时，DEF+5 造成的伤害总值+5' },
    { name: '重热量', desc: '获得等同于DEF的额外ATK（最大30）减少同等SPD（最大30）' },
    { name: '肌！肉！', desc: '在背包的超重格被使用时，不再减少移动格，同时ATK+10' },
  ],
  II: [
    { name: '激昂', desc: 'DEF减半，获得等同于全额DEF的额外HP' },
    { name: '灼热化', desc: '每2次近战攻击后，下一次攻击还会额外造成一次等同于本次攻击造成的税前伤害的魔术伤害（枪械无效）' },
    { name: '练金术II', desc: '战斗中获得的PP+20% 若同时具备练金术I则变为30%' },
    { name: '霸臣的食桌', desc: '在战斗中进食将会在本次战斗中+25HP最大值。每场战斗限一次' },
    { name: '不择手段', desc: '当背包里“普通”稀有度的素材大于10个时，主手的武器ATK加值变为1.5倍' },
    { name: '超越计算', desc: '每次使用buff时可以在本次战斗中获得2点永久智力' },
    { name: '奔流', desc: '造成近战伤害时，如果判定百分比≥8，则可以再攻击一次' },
    { name: '战略视野', desc: '跳过自己的第一个回合，为所有友军赋予2次优势' },
    { name: '剑戟怒涛', desc: '对同一名敌人每造成伤害就能获得3点速度直到该敌人死亡。同时只有一名敌人能触发此效果，若中途改变目标也会清零' },
    { name: '鱼民的祝福', desc: '在水边环境战斗时，SPD+6。每回合结束时回复10HP' },
    { name: '精灵加护', desc: '受到伤害时，若敌人的投掷判定结果≥8则伤害总值额外减少8点' },
  ],
  III: [
    { name: '拟似铁心', desc: '免疫一切精神异常。每次成功免疫精神异常时获得一次优势' },
    { name: '贰天壹流', desc: '现在可以同时装备并使用两把武器(刺剑,长剑,长枪,手斧,匕首,手枪,冲锋枪)只有主武器可以触发武器技能' },
    { name: '练金术III', desc: '战斗后获得的PP+30% 若同时具备练金术I和II则变为+60%' },
    { name: '刺杀机-再', desc: '战斗中造成近战伤害后可以使用手枪进行一次奖励射击（若有的话）' },
    { name: '暗剑', desc: '位于敌人身后发动攻击时，暴击伤害+300%' },
    { name: '埋伏', desc: '使用枪械时可以放弃本回合的攻击，下回合对同一目标造成双倍伤害同时判定百分比+2，总伤害+10' },
    { name: '写影身画鬼', desc: '使用魔术或巫毒术后，下一回合一个影子将会对同样的目标使用一次效果减半的相同术式，无视距离。若目标死亡则无效' },
    { name: '高速思考', desc: '魔术的魔力消耗减半（向上取整）' },
    { name: '冲刺', desc: '攻击后可以选择是否移动两格' },
    { name: '毅力', desc: '受到致命伤时余留一点HP。限一次' },
    { name: '亡灵之舞', desc: '每次受到攻击时，敌人的投掷判定结果+1（不影响总值）ATK+8，本场战斗中每击杀一名敌人额外+10' },
  ],
}

const heroSkillList = [
  { name: '不动铁心', desc: '每回合减少10层精神异常的层数。暴击触发范围+2 暴击伤害提升至300%' },
  { name: '未踏军神之路', desc: 'ATK+30 EVA+20 RES+20 DEF-20 如果周围12格内有队友则失效' },
  { name: '落文-春夏秋冬题', desc: '每个自己的第一二个回合开始时，为自己以及周围5格内的友军回复14点HP。第三四个回合效果变为赋予自己以及友军一次优势同时ATK+14。结束后循环' },
  { name: '弓穿独霞，彷徨之心', desc: '每次射击时获得2层特殊状态“待机”10层后清除“待机”状态，并且接下来的三回合内每回合可以额外发动一次攻击，额外攻击时投掷判定点数+2。射击时还可以造成暴击，暴击范围为投掷判定结果为10' },
]

function isPassiveIReward(r) {
  const t = r?.content || ''
  return (t.includes('被动页I') || t.includes('被动I')) &&
         !t.includes('被动页II') && !t.includes('被动II') &&
         !t.includes('被动页III') && !t.includes('被动III')
}

function isPassiveIIReward(r) {
  const t = r?.content || ''
  return (t.includes('被动页II') || t.includes('被动II')) &&
         !t.includes('被动页III') && !t.includes('被动III')
}

function isPassiveIIIReward(r) {
  const t = r?.content || ''
  return t.includes('被动页III') || t.includes('被动III')
}

function isHeroReward(r) {
  const t = r?.content || ''
  return t.includes('英雄技能') || t.includes('英名铭刻')
}

// 所有物品库
const itemCatalog = ref([])          
const loadingItems = ref(false)

// 物品种类迷你图标
// 武器：按大类（category）
// 防具/素材/物品：按小类（sub_type）
// 食物：统一一个
const itemTypeIcons = {
  // ===== 武器（大类）=====
  '刀剑': '/items/刀剑.png',
  '长枪': '/items/长枪.png',
  '斧子': '/items/斧子.png',
  '弓箭': '/items/弓箭.png',
  '枪械': '/items/枪械.png',
  '魔导用具': '/items/魔导用具.png',
  '盾牌': '/items/盾牌.png',

  // ===== 防具（小类）=====
  '头盔': '/items/头盔.png',
  '胸甲': '/items/胸甲.png',
  '护腿': '/items/护腿.png',
  '背包': '/items/背包.png',

  // ===== 素材（小类）=====
  '常见素材': '/items/常见素材.png',
  '稀有素材': '/items/稀有素材.png',
  'Rarität': '/items/罕世遗物.png',   // 文件名可按你实际命名改

  // ===== 物品（小类）=====
  '药物': '/items/药物.png',
  '军工': '/items/军工.png',
  '任务用品': '/items/任务用品.png',
  '其他': '/items/其他.png',

  // ===== 食物 =====
  '食物': '/items/食物.png',
}

function getItemIcon(item) {
  if (!item) return ''
  // 先匹配小类（头盔、药物、Rarität 等）
  if (item.sub_type && itemTypeIcons[item.sub_type]) {
    return itemTypeIcons[item.sub_type]
  }
  // 再匹配大类（刀剑、枪械、食物等）
  if (item.category && itemTypeIcons[item.category]) {
    return itemTypeIcons[item.category]
  }
  // 物品单独指定的 icon（可选）
  if (item.icon) return item.icon
  return ''
}

// 房间相关
const roomName = ref('')
const gmPassword = ref('')
const joinCode = ref('')
const joinGmPassword = ref('')
const currentSession = ref(null)
const isGM = ref(false)
const message = ref('')

const myCharacterName = ref('')
const claimNameInput = ref('')

const handbookFrom = ref('room')  // 从哪里进入手册，方便返回
const handbookClass = ref(null)   // 当前查看的职业介绍

function openHandbook(from = 'room') {
  handbookFrom.value = from
  handbookClass.value = null
  page.value = 'handbook'
}

function backFromHandbook() {
  if (handbookClass.value) {
    handbookClass.value = null  // 先退回手册目录
    return
  }
  page.value = handbookFrom.value
}

function openClassInHandbook(className) {
  handbookClass.value = className
}

const skillPageTab = ref('I')

function openPassivePage(tab = 'I') {
  skillPageTab.value = tab
  page.value = 'passive'
}

function openHeroPage() {
  page.value = 'hero'
}

function addAbilitySkill(tier, skill) {
  if (!currentCharacter.value) return
  if (!currentCharacter.value.abilitySkills) {
    currentCharacter.value.abilitySkills = { I: null, II: null, III: null }
  }

  const level = currentCharacter.value.level || 1
  const list = currentCharacter.value.abilitySkills[tier] || []
  const maxSlots = { I: 2, II: 2, III: 1, hero: 1 }
  const max = maxSlots[tier] || 1

  if (list.some(s => s.name === skill.name)) {
    alert('已经拥有该技能')
    return
  }
  if (list.length >= max) {
    alert(`「被动${tier === 'hero' ? '英雄技能' : tier}」栏位已满（最多 ${max} 个）`)
    return
  }

  // 按等级解锁对应栏位
  const nextIndex = list.length // 即将填入的第几个（0 起）
  if (tier === 'I') {
    if (nextIndex === 0 && level < 2) { alert('需要达到 2 级才能选择第一个被动 I'); return }
    if (nextIndex === 1 && level < 4) { alert('需要达到 4 级才能选择第二个被动 I'); return }
  }
  if (tier === 'II') {
    if (nextIndex === 0 && level < 6) { alert('需要达到 6 级才能选择第一个被动 II'); return }
    if (nextIndex === 1 && level < 7) { alert('需要达到 7 级才能选择第二个被动 II'); return }
  }
  if (tier === 'III') {
    if (level < 10) { alert('需要达到 10 级才能选择被动 III'); return }
  }
  if (tier === 'hero') {
    if (level < 15) { alert('需要达到 15 级才能选择英雄技能'); return }
  }

  if (!confirm(`确认添加技能「${skill.name}」？`)) return
  list.push({ name: skill.name, desc: skill.desc })
currentCharacter.value.abilitySkills[tier] = list
  alert('已添加')
}

function removeAbilitySkill(tier, index) {
  if (!confirm('确认移除该技能？')) return
  currentCharacter.value.abilitySkills[tier].splice(index, 1)
}

// 角色相关
const characters = ref([])
const newCharacterName = ref('')
const newPlayerName = ref('')
const currentCharacter = ref(null)
const saving = ref(false)

function itemBagBonus(item) {
  if (!item) return { bag: 0, over: 0 }
  let bag = Number(item.bag_slots ?? item.capacity ?? 0) || 0
  let over = Number(item.overweight_slots ?? item.overweight_capacity ?? 0) || 0
  // 数据库还没写列时，制式基础背包仍按设计值生效
  if (bag === 0 && over === 0 && String(item.name || '').includes('制式基础背包')) {
    bag = 45
    over = 10
  }
  return { bag, over }
}

function equippedSlotBonuses() {
  const eq = currentCharacter.value?.inventory?.equipment
  if (!eq) return { bag: 0, over: 0 }
  let bag = 0
  let over = 0
  for (const slot of ['helmet', 'chest', 'legs', 'mainHand', 'offHand', 'amulet', 'backpack']) {
    const b = itemBagBonus(getItemById(eq[slot]))
    bag += b.bag
    over += b.over
  }
  return { bag, over }
}

const backpackCapacity = computed(() => {
  const extra = equippedSlotBonuses().bag
  return extra > 0 ? extra : 5
})

const overweightCapacity = computed(() => equippedSlotBonuses().over)

const backpackUsed = computed(() => {
  if (!currentCharacter.value?.inventory?.items) return 0
  const eq = currentCharacter.value.inventory.equipment || {}
  const equippedIds = new Set(Object.values(eq).filter(Boolean).map(id => String(id)))
  let total = 0
  for (const entry of currentCharacter.value.inventory.items) {
    if (equippedIds.has(String(entry.item_id))) continue
    const item = getItemById(entry.item_id)
    total += ((item && item.slots) ? Number(item.slots) : 1) * (entry.quantity || 1)
  }
  return total
})

// 正常格占用（不超过容量）
const normalUsed = computed(() => Math.min(backpackUsed.value, backpackCapacity.value))

// 超重格占用
const overweightUsed = computed(() => Math.max(0, backpackUsed.value - backpackCapacity.value))

// 总可装：正常 + 超重
const totalCapacity = computed(() => backpackCapacity.value + overweightCapacity.value)

function canFitItem(itemId, quantity = 1) {
  const item = getItemById(itemId)
  const need = ((item && item.slots) ? item.slots : 1) * quantity
  return backpackUsed.value + need <= totalCapacity.value
}

// GM 发放物品相关
const showGrantPanel = ref(false)
const showSkillGrant = ref(false)
const grantTargetId = ref('')      // 目标角色 id
const grantItemId = ref('')        // 要发放的物品 id
const grantQuantity = ref(1)
const grantExpandedCategory = ref('')
const grantExpandedSubType = ref('')

// 固定分类树
// 第一层：武器 / 防具 / 素材 / 物品 / 食物
// 武器下面再分：刀剑、长枪、枪械、斧子、魔导用具、盾牌
const categoryTree = {
  '武器': {
    '刀剑': ['长剑', '刺剑', '大剑', '匕首'],
    '长枪': ['长枪', '骑枪'],
    '枪械': ['手枪', '冲锋枪', '霰弹枪', '步枪', '狙击枪'],
    '斧子': ['巨斧', '手斧'],
    '弓箭': ['长弓', '弩'],
    '魔导用具': ['魔杖', '活体魔导书', '硬册魔导书', '魔导键'],
    '盾牌': ['长盾', '小盾']
  },
  '防具': {
    '头盔': ['头盔'],
    '胸甲': ['胸甲'],
    '护腿': ['护腿'],
    '背包': ['背包']
},
  '素材': {
    '常见素材': ['常见素材'],
    '稀有素材': ['稀有素材'],
    'Rarität': ['Rarität']
  },
  '物品': {
    '药物': ['药物'],
    '军工': ['军工'],
    '任务用品': ['任务用品'],
    '其他': ['其他']
  },
  '食物': {
    '食物': ['食物']
  }
}

const grantCategories = computed(() => Object.keys(categoryTree))

const grantExpandedWeaponType = ref('')  // 武器下的第二层（刀剑/长枪等）

function getWeaponTypes(topCategory) {
  return Object.keys(categoryTree[topCategory] || {})
}

function getSubTypesByCategory(topCategory, midCategory) {
  return (categoryTree[topCategory] && categoryTree[topCategory][midCategory]) || []
}

// 根据中间分类名（如「刀剑」）和具体小类找物品
// 数据库里 category 存的是「刀剑」「长枪」等
function getItemsByCategoryAndSub(topCategory, midCategory, subType) {
  if (topCategory === '武器') {
    // 武器：数据库 category = 刀剑/长枪/... ，sub_type = 长剑/手枪/...
    return itemCatalog.value.filter(i =>
      i.category === midCategory && (i.sub_type || '未分类') === subType
    )
  }
  // 素材 / 防具 / 物品 / 食物：
  // 数据库 category = 素材/防具/... ，sub_type = Rarität/头盔/...
  return itemCatalog.value.filter(i =>
    i.category === topCategory && (i.sub_type || '未分类') === subType
  )
}

function toggleGrantCategory(cat) {
  if (grantExpandedCategory.value === cat) {
    grantExpandedCategory.value = ''
    grantExpandedWeaponType.value = ''
    grantExpandedSubType.value = ''
  } else {
    grantExpandedCategory.value = cat
    grantExpandedWeaponType.value = ''
    grantExpandedSubType.value = ''
  }
}

function toggleGrantWeaponType(type) {
  if (grantExpandedWeaponType.value === type) {
    grantExpandedWeaponType.value = ''
    grantExpandedSubType.value = ''
  } else {
    grantExpandedWeaponType.value = type
    grantExpandedSubType.value = ''
  }
}

function toggleGrantSubType(sub) {
  grantExpandedSubType.value = grantExpandedSubType.value === sub ? '' : sub
}

function selectGrantItem(itemId) {
  grantItemId.value = itemId
  grantExpandedCategory.value = ''
  grantExpandedWeaponType.value = ''
  grantExpandedSubType.value = ''
}

async function grantItemToCharacter() {
  if (!isGM.value) {
    alert('只有 GM 可以发放物品')
    return
  }
  if (!grantTargetId.value) {
    alert('请选择目标角色')
    return
  }
  if (!grantItemId.value) {
    alert('请选择要发放的物品')
    return
  }
  const qty = grantQuantity.value || 1
  if (qty < 1) {
    alert('数量至少为 1')
    return
  }

  // 找到目标角色
  const target = characters.value.find(c => c.id === grantTargetId.value)
  if (!target) {
    alert('找不到目标角色')
    return
  }

  // 确保 inventory 结构正确
  let inv = target.inventory
  if (!inv || Array.isArray(inv)) {
    inv = { items: [], equipment: { helmet: null, chest: null, legs: null, mainHand: null, offHand: null, amulet: null, backpack: null } }
  }
  if (!inv.items) inv.items = []

  // 如果已有该物品则增加数量，否则新增
  const existing = inv.items.find(i => i.item_id === grantItemId.value)
  if (existing) {
    existing.quantity = (existing.quantity || 0) + qty
  } else {
    inv.items.push({
      id: Date.now(),
      item_id: grantItemId.value,
      quantity: qty
    })
  }

const eq = inv.equipment || {}
let capacity = 0
let overCap = 0
for (const slot of ['helmet', 'chest', 'legs', 'mainHand', 'offHand', 'amulet', 'backpack']) {
  const it = itemCatalog.value.find(i => i.id === eq[slot])
  const b = itemBagBonus(it)
  capacity += b.bag
  overCap += b.over
}
if (capacity <= 0) capacity = 5
const totalCap = capacity + overCap
const equippedIds = new Set(Object.values(eq).filter(Boolean).map(id => String(id)))

let used = 0
for (const entry of inv.items) {
  if (equippedIds.has(String(entry.item_id))) continue
  const it = itemCatalog.value.find(i => i.id === entry.item_id)
  used += ((it && it.slots) ? it.slots : 1) * (entry.quantity || 1)
}

const grantItem = itemCatalog.value.find(i => i.id === grantItemId.value)
const need = ((grantItem && grantItem.slots) ? grantItem.slots : 1) * qty

if (used + need > totalCap) {
  alert(`空间不足：需要 ${need} 格，剩余 ${totalCap - used} 格（含超重格）`)
  return
}

  // 保存到数据库
  const { error } = await supabase
    .from('characters')
    .update({ inventory: inv })
    .eq('id', grantTargetId.value)

  if (error) {
    alert('发放失败：' + error.message)
    return
  }

  const grantExpandedCategory = ref('')   // 当前展开的大类
const grantExpandedSubType = ref('')    // 当前展开的小类

// 获取所有大类（去重）
const grantCategories = computed(() => {
  const set = new Set(itemCatalog.value.map(i => i.category))
  return Array.from(set).sort()
})

// 某个大类下的所有小类
function getSubTypesByCategory(category) {
  const set = new Set(
    itemCatalog.value
      .filter(i => i.category === category)
      .map(i => i.sub_type || '未分类')
  )
  return Array.from(set).sort()
}

// 某个大类 + 小类下的物品
function getItemsByCategoryAndSub(category, subType) {
  return itemCatalog.value.filter(i =>
    i.category === category && (i.sub_type || '未分类') === subType
  )
}

function toggleGrantCategory(cat) {
  if (grantExpandedCategory.value === cat) {
    grantExpandedCategory.value = ''
    grantExpandedSubType.value = ''
  } else {
    grantExpandedCategory.value = cat
    grantExpandedSubType.value = ''
  }
}

function toggleGrantSubType(sub) {
  grantExpandedSubType.value = grantExpandedSubType.value === sub ? '' : sub
}

function selectGrantItem(itemId) {
  grantItemId.value = itemId
  // 选中后自动收起，保持界面简洁
  grantExpandedCategory.value = ''
  grantExpandedSubType.value = ''
}

  // 如果当前正在查看这个角色，同步更新界面
  if (currentCharacter.value && currentCharacter.value.id === grantTargetId.value) {
    currentCharacter.value.inventory = inv
  }

  // 刷新角色列表
  await loadCharacters()

  alert('发放成功！')
  grantItemId.value = ''
  grantQuantity.value = 1
  showGrantPanel.value = false
}

// 物品栏相关
const newItemName = ref('')
const newItemQuantity = ref(1)
const expandedItemIndex = ref(-1)
const classIntroExpanded = ref(false)
const noticeExpanded = ref(false)
const chatExpanded = ref(false)
const noticeDraft = ref('')
const chatDraft = ref('')

const mainHandExpanded = ref(false)   // 主手是否展开选择面板
const offHandExpanded = ref(false)    // 副手是否展开选择面板
const otherSlotExpanded = ref('')     // 其他栏位展开状态

// 获取背包中某个栏位实际拥有的大类（排除已被其他栏位装备的物品）
function itemAttackRange(item) {
  if (!item) return 0
  if (item.attack_range != null && item.attack_range !== '') return Number(item.attack_range) || 0
  const m = String(item.description || '').match(/攻击距离[:：]\s*(\d+)/)
  return m ? Number(m[1]) : 0
}
function canEquipIn(item, slot) {
  if (!item) return false
  if (slot === 'mainHand') return item.slot === 'mainHand' || item.slot === 'twoHand'
  if (slot === 'offHand') return item.slot === 'offHand' || item.slot === 'twoHand'
  return item.slot === slot
}
const attackRange = computed(() => {
  const eq = currentCharacter.value?.inventory?.equipment
  if (!eq) return 0
  let total = 0
  for (const slot of ['helmet', 'chest', 'legs', 'mainHand', 'offHand', 'amulet', 'backpack']) {
    total += itemAttackRange(getItemById(eq[slot]))
  }
  return total
})
function getOwnedCategories(slot) {
  if (!currentCharacter.value?.inventory?.items) return []
  const equippedIds = Object.values(currentCharacter.value.inventory.equipment || {})
    .filter(id => id && id !== currentCharacter.value.inventory.equipment[slot])
  const cats = new Set()
  currentCharacter.value.inventory.items.forEach(entry => {
    if (equippedIds.includes(entry.item_id)) return
    const item = getItemById(entry.item_id)
    if (!item || !canEquipIn(item, slot)) return
    cats.add(item.category)
  })
  return Array.from(cats)
}

// 获取某大类下可用于该栏位的物品（排除已被装备的）
function getItemsByCategory(slot, category) {
  if (!currentCharacter.value?.inventory?.items) return []
  const equippedIds = Object.values(currentCharacter.value.inventory.equipment || {})
    .filter(id => id && id !== currentCharacter.value.inventory.equipment[slot])

  return currentCharacter.value.inventory.items
    .map(entry => {
      const item = getItemById(entry.item_id)
      return item ? { ...entry, item } : null
    })
    .filter(x => {
      if (!x) return false
      if (equippedIds.includes(x.item_id)) return false
      if (x.item.category !== category) return false
      return canEquipIn(x.item, slot)
    })
}

const GEAR_STAT_KEYS = [
  ['strength', 'strength'],
  ['agility', 'agility'],
  ['intelligence', 'intelligence'],
  ['atk', 'atk'],
  ['hp', 'hp_max'],
  ['def', 'def'],
  ['res', 'res'],
  ['spd', 'spd']
]
function gearBonus(item) {
  const bonus = {}
  if (!item) return bonus
  for (const [from, to] of GEAR_STAT_KEYS) {
    const n = Number(item[from]) || 0
    if (n) bonus[to] = n
  }
  return bonus
}
function applyGearDelta(item, sign) {
  const c = currentCharacter.value
  if (!c || !item || !sign) return
  const bonus = gearBonus(item)
  for (const key of Object.keys(bonus)) {
    c[key] = (Number(c[key]) || 0) + bonus[key] * sign
  }
  if (bonus.hp_max) c.hp_current = (Number(c.hp_current) || 0) + bonus.hp_max * sign
}
function syncEquippedBonuses() {
  const c = currentCharacter.value
  if (!c?.inventory?.equipment) return
  if (!c.inventory.gearApplied) c.inventory.gearApplied = {}
  const eq = c.inventory.equipment
  const applied = c.inventory.gearApplied
  for (const slot of Object.keys(eq)) {
    const id = eq[slot] || null
    const oldId = applied[slot] || null
    if (oldId && oldId !== id) applyGearDelta(getItemById(oldId), -1)
    if (id && id !== oldId) applyGearDelta(getItemById(id), 1)
    applied[slot] = id
  }
}
function equipItem(slot, itemId) {
  if (!currentCharacter.value?.inventory?.equipment) return
  const eq = currentCharacter.value.inventory.equipment
  if (!currentCharacter.value.inventory.gearApplied) currentCharacter.value.inventory.gearApplied = {}
  const applied = currentCharacter.value.inventory.gearApplied
  if (!itemId) {
    unequipItem(slot)
    return
  }
  let moved = false
  for (const key of Object.keys(eq)) {
    if (key !== slot && eq[key] === itemId) {
      eq[key] = null
      applied[key] = null
      moved = true
    }
  }
  const prev = eq[slot]
  if (prev && prev !== itemId) {
    applyGearDelta(getItemById(prev), -1)
    applied[slot] = null
  }
  eq[slot] = itemId
  if (!moved && itemId !== prev) {
    applyGearDelta(getItemById(itemId), 1)
    applied[slot] = itemId
  } else {
    applied[slot] = itemId
  }
}

// 实时订阅
let realtimeChannel = null

// ==================== 职业模板数据 ====================
const classTemplates = {
  '未选择': { name: '未选择', description: '', mainAttribute: '', status: '待补' }
}
// 技能池（待补充具体内容）
const passiveSkillPools = {
  I: [
    { name: '被动I-1', desc: '待补充' },
    { name: '被动I-2', desc: '待补充' },
    { name: '被动I-3', desc: '待补充' }
  ],
  II: [
    { name: '被动II-1', desc: '待补充' },
    { name: '被动II-2', desc: '待补充' },
    { name: '被动II-3', desc: '待补充' }
  ],
  III: [
    { name: '被动III-1', desc: '待补充' },
    { name: '被动III-2', desc: '待补充' },
    { name: '被动III-3', desc: '待补充' }
  ]
}

const activeSkillPool = [
  { name: '大腹便便', cost: 1, desc: '将饱食度归零，并赋予自身10点SHD。' },
  { name: '圣光术', cost: 2, desc: '恢复自身15点HP' },
  { name: '祝福之盾', cost: 2, desc: '赋予自身6点DEF' },
  { name: '重整旗鼓', cost: 3, desc: '解除自身所有的伤口异常，每一个被解除的伤口异常都可以为施法者恢复5HP' },
  { name: '熔炉的加护', cost: 3, desc: '赋予自身两次伤害类型变换（-火属性魔法伤害）' },
  { name: '圣怀斯之歌', cost: 3, desc: '赋予自身暴击率提升（2），持续到战斗结束' },
  { name: '王道宣言', cost: 3, desc: '赋予自身精神异常“堕落”无效状态，持续到战斗结束' },
  { name: '透化', cost: 3, desc: '解除自身所有的异常状态' },
  { name: '伏特压流', cost: 3, desc: '对最远5格外的单一敌人造成10点雷属性魔法伤害。每次使用后在本次战斗中可额外造成10点伤害，并+1行动力消耗' },
  { name: '点火术', cost: 3, desc: '对最远1格外的单一敌人造成10点火属性魔法伤害' },
  { name: '降灵术（风）', cost: 4, desc: '赋予自身三次闪避提升（6）' },
  { name: '免转心境', cost: 4, desc: '赋予自己一回合闪避提升（17）' },
  { name: '暖光的果实', cost: 3, desc: '赋予自身两回合持续恢复状态（10），当造成伤害时提前失效' },
  { name: '宁愈术', cost: 5, desc: '持续施法1~2回合。持续施法期间每回合回复自身以及周边2格内的所有友军11点HP' },
  { name: '钻地术', cost: 4, desc: '赋予自身一回合特殊状态“钻地”，使施法者DEF翻倍并获得一次状态异常免疫效果，状态消失时回复4点HP' },
  { name: '灾厄化', cost: 4, desc: '赋予3格内任意单一友军五回合特殊状态“灾厄化”，使目标+10ATK +2EVA -10RES -10DEF。' },
  { name: '领袖气质', cost: 4, desc: '赋予全体友军两次+8ATK' },
  { name: '狂暴', cost: 4, desc: '赋予自身两回合+12ATK' },
  { name: '卷土重来', cost: 5, desc: '向后移动3格，并在地上留下移动的痕迹。处于移动痕迹上的单位将会减少12点ATK' },
  { name: '假死术', cost: 5, desc: '对自己造成3点纯粹伤害。然后赋予自身一回合特殊状态“假死”，假死期间无法进行任何行动。所有以你为目标的敌人将改变目标' },
  { name: '合轴斩击', cost: 6, desc: '向任意方向移动3格，若路径上有任何【障碍物】则可以额外沿同一方向移动2格。并对单一敌人造成10+ATK加值的物理伤害' },
  { name: '火焰箭', cost: 6, desc: '对最远3格外的单一敌人造成28点火属性魔法伤害' },
  { name: '抽丝剥茧', cost: 5, desc: '召唤一个具备50点HP，没有任何防御力的石墙（1格大小）。石墙会被视为2级障碍。若有单位处于石墙之中，则将被束缚（无法移动，施法）直到石墙消失。' },
  { name: '道化机巧，其一', cost: 5, desc: '召唤一个具备30点HP，没有任何防御力，无法移动的持续三回合的人型告示牌（1格大小）。告示牌将会嘲讽所有野兽目标，其他类型的单位也可能会视其为敌人。攻击告示牌的敌人将会掉落10PP。若三回合后告示牌任然存活，它将会爆炸并对周边2格内所有单位造成等同于剩余HP的爆炸物理伤害' },
  { name: '金流', cost: 5, desc: '召唤一缕锐利的金粉攻击面前3×2范围的敌人，造成40点物理伤害' },
  { name: '降咒', cost: 6, desc: '持续施法1回合，随后赋予全场任意一名友方单位精神异常“降咒”。使其+15ATK，+5 SPD，+8 SHD，并清除目标的所有精神异常' },
  { name: '隼击刺击', cost: 6, desc: '以最远5格外任意【障碍物】【召唤物】为目标，使用钩爪将自己牵引到目标旁，并对路径上的所有敌人造成8点物理伤害' },
  { name: '热熔术', cost: 6, desc: '持续施法1回合后，召唤一颗熔岩球。随后可将熔岩球中的熔岩射出对最远7格的单一目标造成30点火属性魔法伤害，最多3次。或将完整的熔岩球射出对最远5格外的2×2范围造成10次6点火属性伤害' },
  { name: '胧影之潭', cost: 6, desc: '将最远5格外的2×2区域变为胧影之潭持续三回合。处于胧影之潭的敌人将会减少10点SPD，并且在进入时受到6点毒素魔法伤害' },
  { name: '抽丝剥茧-锐', cost: 8, desc: '对最远2格外的单一敌人造成80点魔法伤害。若命中投掷结果为1d20=18~20，则秒杀人类、野兽等活体目标' },
  { name: '战吼术', cost: 5, desc: '以自身为中心，在周边3格内发出战吼。赋予范围内所有友军20 SHD。每15点力量可以增加1格作用范围' }
]

const attributeSkillPools = {
  '力量': [
    { threshold: 10, name: '力量技能10', desc: '待补充' },
    { threshold: 20, name: '力量技能20', desc: '待补充' },
    { threshold: 30, name: '力量技能30', desc: '待补充' }
  ],
  '智力': [
    { threshold: 10, name: '智力技能10', desc: '待补充' },
    { threshold: 20, name: '智力技能20', desc: '待补充' },
    { threshold: 30, name: '智力技能30', desc: '待补充' }
  ],
  '敏捷': [
    { threshold: 10, name: '敏捷技能10', desc: '待补充' },
    { threshold: 20, name: '敏捷技能20', desc: '待补充' },
    { threshold: 30, name: '敏捷技能30', desc: '待补充' }
  ]
}

function randomChoices(pool, count = 3) {
  const arr = [...pool]
  const result = []
  while (result.length < count && arr.length) {
    const i = Math.floor(Math.random() * arr.length)
    result.push(arr.splice(i, 1)[0])
  }
  return result
}
const passiveChoices = ref({ I: null, II: null, III: null })
const activeChoices = ref([null, null, null])

function rollPassiveChoices(tier) {
  const pool = passiveSkillList[tier] || []
  passiveChoices.value[tier] = randomChoices(pool, 5)
}

function selectPassive(tier, skill) {
  if (!currentCharacter.value.abilitySkills) {
    currentCharacter.value.abilitySkills = { I: null, II: null, III: null }
  }
  currentCharacter.value.abilitySkills = {
    ...currentCharacter.value.abilitySkills,
    [tier]: { name: skill.name, desc: skill.desc }
  }
  passiveChoices.value[tier] = null
  saveCharacter(false)
}

function rollActiveChoices(index) {
  const used = new Set()
  for (let i = 0; i < 3; i++) {
    if (i === index) continue
    for (const s of (activeChoices.value[i] || [])) {
      if (s?.name) used.add(s.name)
    }
    const chosen = currentCharacter.value?.activeSkills?.[i]
    if (chosen?.name) used.add(chosen.name)
  }
  const pool = activeSkillPool.filter(s => !used.has(s.name))
  activeChoices.value[index] = randomChoices(pool, 5)
}

function selectActive(index, skill) {
  if (!currentCharacter.value.activeSkills) {
    currentCharacter.value.activeSkills = [null, null, null]
  }
  const next = [...currentCharacter.value.activeSkills]
  next[index] = { name: skill.name, desc: skill.desc, cost: skill.cost }
  currentCharacter.value.activeSkills = next
  activeChoices.value[index] = null
  saveCharacter(false)
}

const unlockedAttributeSkills = computed(() => {
  if (!currentCharacter.value || !currentClassInfo.value) return []
  const main = currentClassInfo.value.mainAttribute
  if (!main || !attributeSkillPools[main]) return []
  let val = 0
  if (main === '力量') val = currentCharacter.value.strength || 0
  else if (main === '智力') val = currentCharacter.value.intelligence || 0
  else if (main === '敏捷') val = currentCharacter.value.agility || 0
  return attributeSkillPools[main].filter(s => val >= s.threshold)
})







function seededShuffle(arr, seed) {
  const a = [...arr]
  let s = seed >>> 0
  for (let i = a.length - 1; i > 0; i--) {
    s = (s * 1664525 + 1013904223) >>> 0
    const j = s % (i + 1)
    ;[a[i], a[j]] = [a[j], a[i]]
  }
  return a
}
function getSpecializationPool(subclass) {
  const all = []
  for (const cat of Object.values(specializationDatabase)) {
    if (cat[subclass]) all.push(...cat[subclass])
  }
  if (!all.length) return []
  const seed = (currentMission.value?.id || currentSession.value?.id || 1) * 997 + subclass.length * 13
  return seededShuffle(all, seed).slice(0, 3)
}
function ensureSpecializations() {
  if (!currentCharacter.value.specializations) currentCharacter.value.specializations = []
}
function addSpecialization(item) {
  ensureSpecializations()
  const list = currentCharacter.value.specializations
  if (list.length >= 2) { alert('最多选择 2 项专精'); return }
  if (list.some(s => s.name === item.name)) { alert('已选择该项'); return }
  list.push({ name: item.name, desc: item.desc, subclass: currentCharacter.value.specialization_sub })
}
function removeSpecialization(i) {
  ensureSpecializations()
  currentCharacter.value.specializations.splice(i, 1)
}

// 完整魔术表（按册 + 种类）
const magicList = {
  volume1: {
    title: '一册魔术（日常）',
    spells: [
      { name: '道化机巧，其一', type: '控制', desc: '召唤一个具备30点HP，没有防御力，持续三回合的人型告示牌。告示牌将会嘲讽所有野兽目标，其他类型的单位也可能会视其为敌人。每名以告示牌为目标的单位死亡时额外掉落5PP（7）' },
      { name: '抽丝剥茧', type: '控制&防御', desc: '提取大地中最为优质的岩石，将岩石升至地表形成一堵石墙。石墙具备50点HP并且没有防御力。若有单位处于石墙之中，则将被束缚（无法移动，施法）直到石墙消失。（7）' },
      { name: '卷土重来', type: '防御', desc: '向后移动3格，并在地上留下移动的痕迹。处于移动痕迹上的单位将会减少12点ATK（10）' },
      { name: '钻地术', type: '防御&回复', desc: '钻入地面之中。钻地期间DEF翻倍并获得一次状态异常免疫效果，结束钻地时回复4点HP。钻地持续1回合（10）' },
      { name: '宁愈术', type: '回复', desc: '持续施法1~2回合。持续施法期间每回合回复自身以及周边4格内的所有友军10点HP（11）' },
      { name: '酸腐兵械', type: '增益', desc: '赋予3格内的友军特殊状态“酸腐兵械”每次攻击后固定造成10点腐蚀魔法伤害。持续3回合（7）' },
      { name: '灾厄化', type: '增益', desc: '赋予3格内的友军特殊状态“灾厄化”使其+8DEF -8RES。持续5回合（9）' },
      { name: '伏特压流', type: '伤害', desc: '对最远5格外的单一目标造成10点电属性魔法伤害。每次使用后在本次战斗中+10本魔术造成的伤害上限，+1魔力消耗（8）' },
      { name: '点火术', type: '伤害', desc: '对最远1格外的敌人造成14点火属性魔法伤害（5）' },
      { name: '热熔术', type: '伤害', desc: '持续施法1回合后，召唤一颗熔岩球。随后可将熔岩球中的熔岩射出对最远7格的单一目标造成30点火属性魔法伤害，最多6次。或将完整的熔岩球射出对最远5格外的2×2范围造成10次6点火属性伤害（13）' }
    ]
  },
  volume2: {
    title: '二册魔术（日常）',
    spells: [
      { name: '胧影之潭', type: '伤害', desc: '将最远5格外的2×2区域变为胧影之潭。处于其中的敌人将会减少10点SPD，并且在回合结束时受到6点伤害（16）' },
      { name: '金流', type: '伤害', desc: '召唤一缕锐利的金粉攻击前方4×3范围的敌人，造成40点物理伤害。（17）' },
      { name: '焚化爆弹', type: '伤害', desc: '持续施法1回合凝练出一颗炽热的爆弹，随后爆弹将会对自身周围4格范围内的所有单位（包括友军）造成两次30点火属性魔法伤害。（20）' },
      { name: '火焰箭', type: '伤害', desc: '对最远4格外的敌人造成28点火属性魔法伤害（10）' },
      { name: '修复术', type: '回复', desc: '瞬间恢复自己或最远2格外的一名友军16点HP（17）' },
      { name: '神智之楔', type: '回复', desc: '操控最远6格外的一名友军的神智，持续2回合。生效期间目标友军不会受到致死性伤害（15）' },
      { name: '幻惑术', type: '控制', desc: '创造一个可控的自身幻象。幻象的HP等同于施法者，不具备防御力，移动格+2。敌人可能会以此幻象为目标（15）' },
      { name: '歌达佩斯大饭店之门', type: '控制', desc: '在最远5格处召唤一扇门扉，经过门扉的敌人将强制停在门扉处投掷判定决定其命运。1~3：被眩晕一回合 4~6：被传送到地图上任意地点 7~9：每回合受到15点虚无伤害 10：受到100点物理伤害（22）' },
      { name: '圣光术', type: '增益', desc: '以自身为中心周围3格的所有友军获得3回合的堕落免疫状态（15）' },
      { name: '橡皮术', type: '防御', desc: '三回合内DEF+4，并且以你为目标的敌人在攻击时将会获得一次劣势（18）' }
    ]
  },
  volume3: {
    title: '三册魔术（专业）',
    spells: [
      { name: '毒香徊天', type: '伤害&控制', desc: '以自身为中心，在周围6格内释放酸雾云，酸雾云持续5回合。其中的敌人每在酸雾云内移动1格就会受到3点腐蚀魔法伤害，若敌人在酸雾云中结束回合，则下一次在酸雾云中移动时受到的伤害+1，最多叠加4次。（37）' },
      { name: '希望信标', type: '增益', desc: '在自身所在位置召唤一个拥有10点HP，不具备防御力的信标。信标将会向全图的友军提供增益，使其受到的单次生命恢复效果必定为最大值（33）' },
      { name: '降咒', type: '增益', desc: '持续施法1回合，随后对全场任意一名友方单位降咒。使其+10力量，+5 SPD，+8 ATK，并清除目标的所有精神异常（32）' },
      { name: '战吼术', type: '防御', desc: '以自身为中心，在周边3格内发出战吼。范围内的友军+20 DEF。每15点力量可以增加1格作用范围（35）' },
      { name: '假死术', type: '防御', desc: '对自己造成3点纯粹伤害。然后进入一回合假死状态，期间无法进行任何行动。所有以你为目标的敌人将改变目标（29）' }
    ]
  },
  volume4: {
    title: '四册魔术（军工）',
    spells: [
      { name: '抽丝剥茧-锐', type: '伤害', desc: '将单一目标的心脏从其体内剥出，造成80点魔法伤害。若投掷结果为1d10=9 or 10，则秒杀人类、野兽等活体目标。' }
    ]
  },
  volume5: {
    title: '五册魔术（军工）',
    spells: []   // 目前空缺
  },
  volume6: {
    title: '六册魔术（神域）',
    spells: []   // 目前空缺
  }
}

// Buff表（按附件三色分类）
const buffList = {
  red: [  // 伤害增益 · 红
    { name: '熔炉的加护', desc: '熔炉室的秘技。为近战武器施加熔炉的加护，将下两次攻击的伤害类型变为火属性的魔法伤害（cost10）' },
    { name: '暴烈的果实', desc: '恩赐之实。获得一颗暴烈果实，食用后本场战斗中+20ATK，受到伤害后失效（cost10）' },
    { name: '军神的加护', desc: '被誉为战斗机器的军神的加护。本回合对人类敌人造成伤害时，判定百分比+1（cost5）' },
    { name: '蛇牙', desc: '遥远大陆的巫毒精髓。接下来的三次攻击造成伤害时，给予敌人4层剧毒（cost9）（10层时每回合受到8点剧毒魔法伤害，20层时受到16点…上限30层）' },
    { name: '狐火之霜', desc: '远东之国的秘术。获得冰属性魔法伤害抗性+5。下两次攻击在造成伤害前将永久减少敌人8DEF（cost18）' },
    { name: '诺伦尼尔的祝福', desc: '向命运的祈祷。本场战斗中在自己回合内主动发动的攻击判定结果+1（不影响最大值）（cost20）' },
    { name: '圣怀斯之歌', desc: '歌谣有曰，汝应痛击恶敌。本场战斗中暴击的触发范围+1（cost15）' }
  ],
  green: [  // 恢复增益 · 绿
    { name: '圣母之光', desc: '高尚之光。回复自身15点HP（cost5）' },
    { name: '暖光的果实', desc: '恩赐之实。食用后获得25×2的持续回复状态，造成伤害时失效（cost10）' },
    { name: '不动之墙', desc: '落日遗迹之墙。获得三次DEF+10效果（cost13）' },
    { name: '龙识日', desc: '远东大陆的传说。免疫下一次伤害≤50的魔术伤害（cost10）' },
    { name: '闭目养神', desc: '免转之境。获得三回合EVA+20（cost15）' },
    { name: '英雄之盾', desc: '于荣光尽头。本场战斗中免疫4点及以下的物理伤害（cost15）' },
    { name: '降灵术（防御）', desc: '降灵术的一种。使用后接下来三次受到伤害前，敌人在判定时获得一次劣势（cost20）' }
  ],
  gold: [  // 其他 · 金
    { name: '澄澈之心', desc: '深呼吸，远离恐惧。解除自身30层精神异常（cost10）' },
    { name: '王道宣言', desc: '守护人民，忠于君主。在本场战斗中免疫精神异常“堕落”（cost10）' },
    { name: '过滤', desc: '静思。解除自身所有的异常状态（cost28）' },
    { name: '重整旗鼓', desc: '不屈不挠。解除自身所有的伤口异常，每接触5层个回复2HP（cost15）' },
    { name: '圣洁的祈祷', desc: '向纯洁神明的祈祷。使用后免疫下一次遭受的异常状态' },
    { name: '大腹便便', desc: '远东异兽的加护。使用后将饱食度归零（cost10）' }
  ]
}

const currentClassInfo = computed(() => {
  if (!currentCharacter.value || !currentCharacter.value.class_name) return null
  return classTemplates[currentCharacter.value.class_name] || null
})

// 主属性加值 = 当前主属性 / 10 向下取整
const mainAttrBonus = computed(() => {
  if (!currentCharacter.value || !currentClassInfo.value) return 0
  const main = currentClassInfo.value.mainAttribute
  let val = 0
  if (main === '力量') val = currentCharacter.value.strength || 0
  else if (main === '智力') val = currentCharacter.value.intelligence || 0
  else if (main === '敏捷') val = currentCharacter.value.agility || 0
  return Math.floor(val / 10)
})

// 判断某个技能是否属于当前主属性
function isMainAttrSkill(skillKey) {
  if (!currentClassInfo.value) return false
  const main = currentClassInfo.value.mainAttribute
  const strengthSkills = ['athletics', 'toughness', 'voodoo', 'intimidate']
  const agilitySkills = ['acrobatics', 'sleight', 'stealth', 'survival', 'animal']
  const intelSkills = ['insight', 'medicine', 'perception', 'deception', 'performance', 'persuasion', 'investigation', 'knowledge']
  
  if (main === '力量') return strengthSkills.includes(skillKey)
  if (main === '敏捷') return agilitySkills.includes(skillKey)
  if (main === '智力') return intelSkills.includes(skillKey)
  return false
}

// 判断是否是职业精通技能（用于高亮）
function isProficientSkill(skillKey) {
  if (!currentClassInfo.value || !currentClassInfo.value.skillBonuses) return false
  return currentClassInfo.value.skillBonuses[skillKey] !== undefined
}

function generateCode() {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'
  let code = ''
  for (let i = 0; i < 6; i++) {
    code += chars.charAt(Math.floor(Math.random() * chars.length))
  }
  return code
}

function saveSessionToLocal() {
  if (currentSession.value) {
    localStorage.setItem('rpg_session', JSON.stringify({
      session: currentSession.value,
      isGM: isGM.value
    }))
  }
}

function restoreSessionFromLocal() {
  const saved = localStorage.getItem('rpg_session')
  if (saved) {
    try {
      const data = JSON.parse(saved)
      if (!data.session || !data.session.code) {
        localStorage.removeItem('rpg_session')
        return false
      }
      currentSession.value = data.session
      isGM.value = data.isGM
      myCharacterName.value = localStorage.getItem('rpg_char_' + data.session.code) || ''
      loadCharacters()
      startRealtime()
      loadCurrentMission()
      // 已绑定角色名 → 大厅；否则 → 房间选角页
      page.value = myCharacterName.value ? 'lobby' : 'room'
      return true
    } catch (e) {
      localStorage.removeItem('rpg_session')
    }
  }
  return false
}

async function createRoom() {
  if (!roomName.value) {
    message.value = '请输入房间名称'
    return
  }
  const code = generateCode()
  const { data, error } = await supabase
    .from('sessions')
    .insert({
      code: code,
      name: roomName.value,
      gm_password: gmPassword.value || null
    })
    .select()
    .single()

  if (error) {
    message.value = '创建失败：' + error.message
  } else {
    currentSession.value = data
    isGM.value = true
    myCharacterName.value = localStorage.getItem('rpg_char_' + currentSession.value.code) || ''
    page.value = 'room'
    saveSessionToLocal()
    loadCharacters()
    loadCurrentMission()
    startRealtime()
  }
}

async function joinRoom() {
  if (!joinCode.value) {
    message.value = '请输入房间码'
    return
  }
  const { data, error } = await supabase
    .from('sessions')
    .select('*')
    .eq('code', joinCode.value.toUpperCase())
    .single()

  if (error || !data) {
    message.value = '找不到这个房间，请检查房间码'
    return
  }

  let gm = false
  if (data.gm_password && joinGmPassword.value && joinGmPassword.value === data.gm_password) {
    gm = true
  }

  currentSession.value = data
  isGM.value = gm
  page.value = 'room'
  saveSessionToLocal()
  loadCharacters()
  loadCurrentMission()
  startRealtime()
}

async function loadCharacters() {
  if (!currentSession.value) return
  const { data, error } = await supabase
    .from('characters')
    .select('*')
    .eq('session_id', currentSession.value.id)
    .order('name', { ascending: true })

  if (!error) {
    characters.value = data || []
  }
}

function startRealtime() {
  if (!currentSession.value) return
  if (realtimeChannel) {
    supabase.removeChannel(realtimeChannel)
  }

  realtimeChannel = supabase
    .channel('room-' + currentSession.value.id)
    .on(
      'postgres_changes',
      {
        event: '*',
        schema: 'public',
        table: 'characters',
        filter: `session_id=eq.${currentSession.value.id}`
      },
      (payload) => {
        loadCharacters()

        if (
          currentCharacter.value &&
          payload.new &&
          payload.new.id === currentCharacter.value.id
        ) {
          const updated = { ...payload.new }

          // ---------- inventory 兼容 ----------
          if (!updated.inventory || Array.isArray(updated.inventory)) {
            const oldItems = Array.isArray(updated.inventory) ? updated.inventory : []
            updated.inventory = {
              items: oldItems,
              equipment: {
                helmet: null,
                chest: null,
                legs: null,
                mainHand: null,
                offHand: null,
                amulet: null,
                backpack: null
              }
            }
          } else {
            if (!updated.inventory.items) updated.inventory.items = []
            if (!updated.inventory.equipment) {
              updated.inventory.equipment = {
                helmet: null,
                chest: null,
                legs: null,
                mainHand: null,
                offHand: null,
                amulet: null,
                backpack: null
              }
            } else {
              const eq = updated.inventory.equipment
              ;['helmet', 'chest', 'legs', 'mainHand', 'offHand', 'amulet', 'backpack'].forEach((k) => {
                if (eq[k] === undefined) eq[k] = null
              })
            }
          }

          // ---------- skills 兼容 ----------
          const defaultSkills = {
            athletics: 4, toughness: 4, voodoo: 4, intimidate: 4,
            acrobatics: 4, sleight: 4, stealth: 4, survival: 4, animal: 4,
            insight: 4, medicine: 4, perception: 4, deception: 4,
            persuasion: 1, knowledge: 1
          }
          if (!updated.skills) {
            updated.skills = { ...defaultSkills }
          } else {
            for (const key in defaultSkills) {
              if (updated.skills[key] === undefined || updated.skills[key] === null) {
                updated.skills[key] = defaultSkills[key]
              }
            }
          }

          // ---------- abilitySkills 兼容 ----------
          updated.abilitySkills = updated.ability_skills || updated.abilitySkills || { I: null, II: null, III: null }
          if (typeof updated.abilitySkills !== 'object' || Array.isArray(updated.abilitySkills)) {
            updated.abilitySkills = { I: null, II: null, III: null }
          }
          updated.activeSkills = updated.active_skills || updated.activeSkills || [null, null, null]
          if (!Array.isArray(updated.activeSkills)) updated.activeSkills = [null, null, null]
          updated.specializations = updated.abilitySkills.specializations || updated.specializations || []

          // ---------- learnedMagic 兼容 ----------
          if (!updated.learnedMagic && updated.learned_magic) {
            updated.learnedMagic = updated.learned_magic
          }
          if (!updated.learnedMagic) {
            updated.learnedMagic = []
          }

          currentCharacter.value = updated
        }
      }
    )
    .on(
      'postgres_changes',
      {
        event: '*',
        schema: 'public',
        table: 'missions',
        filter: `session_id=eq.${currentSession.value.id}`
      },
      () => {
        loadCurrentMission()
      }
    )
    .subscribe()
}

async function createCharacter() {
  if (!newCharacterName.value) {
    alert('请输入角色名')
    return
  }
  const name = newCharacterName.value.trim()
  if (!name) {
    alert('请输入角色名')
    return
  }

  // 同房间角色名不可重复
  const { data: existing } = await supabase
    .from('characters')
    .select('id')
    .eq('session_id', currentSession.value.id)
    .eq('name', name)

  if (existing && existing.length > 0) {
    alert('该房间已存在同名角色，请换一个名字')
    return
  }

  const { error } = await supabase
    .from('characters')
    .insert({
      session_id: currentSession.value.id,
      name: name,
      player_name: newPlayerName.value || '未命名玩家',
      class_name: '未选择',
      path: '',
      level: 1,
      is_locked: false,
      locked_name: null,
      inventory: {
        items: [],
        equipment: {
          helmet: '', chest: '', legs: '',
          mainHand: '', offHand: '', amulet: '', backpack: ''
        }
      },
      skills: {
        athletics: 4, toughness: 4, voodoo: 4, intimidate: 4,
        acrobatics: 4, sleight: 4, stealth: 4, survival: 4, animal: 4,
        insight: 4, medicine: 4, perception: 4, deception: 4,
        persuasion: 1, knowledge: 1
      }
    })

  if (error) {
    alert('创建角色失败：' + error.message)
  } else {
    newCharacterName.value = ''
    newPlayerName.value = ''
    loadCharacters()
  }
}


function saveMyCharacterName(name) {
  myCharacterName.value = name
  if (currentSession.value?.code) {
    localStorage.setItem('rpg_char_' + currentSession.value.code, name)
  }
}

async function claimAndEnterCharacter(char) {
  if (char.is_locked) {
    if (myCharacterName.value && myCharacterName.value === char.name) {
      currentCharacter.value = null
      page.value = 'lobby'
      return
    }
    alert('该角色已被其他玩家扮演')
    return
  }

  const { error } = await supabase
    .from('characters')
    .update({
      is_locked: true,
      locked_name: char.name
    })
    .eq('id', char.id)

  if (error) {
    alert('锁定失败：' + error.message)
    return
  }

  saveMyCharacterName(char.name)
  await loadCharacters()
  currentCharacter.value = null
  await enterLobby()
  const myCharacterId = ref(null)
}

async function enterLobby() {
  page.value = 'lobby'
  await loadCharacters()
}

async function claimByName() {
  const name = (claimNameInput.value || '').trim()
  if (!name) {
    alert('请输入角色名')
    return
  }
  if (!currentSession.value) {
    alert('请先加入房间')
    return
  }

  const { data, error } = await supabase
    .from('characters')
    .select('*')
    .eq('session_id', currentSession.value.id)
    .eq('name', name)
    .maybeSingle()

  if (error || !data) {
    alert('找不到该角色，请检查名字是否正确')
    return
  }

  if (!data.is_locked) {
    // 未锁定：视为首次扮演
    await claimAndEnterCharacter(data)
    return
  }

  // 已锁定：用名字认领
  saveMyCharacterName(name)
  currentCharacter.value = null
  await enterLobby()
}

// GM 解除锁定
async function unlockCharacter(char) {
  if (!isGM.value) {
    alert('只有 GM 可以解除锁定')
    return
  }
  if (!confirm(`确认解除角色「${char.name}」的锁定？玩家将可以重新选择角色。`)) return

  const { error } = await supabase
    .from('characters')
    .update({ is_locked: false, locked_name: null })
    .eq('id', char.id)

  if (error) {
    alert('解锁失败：' + error.message)
  } else {
    if (myCharacterName.value === char.name) {
      myCharacterName.value = ''
      if (currentSession.value?.code) {
        localStorage.removeItem('rpg_char_' + currentSession.value.code)
      }
    }
    loadCharacters()
    alert('已解除锁定')
  }
}

function enterMyCharacterFromLobby(char) {
  if (!char) return
  // 只允许自己的角色（按名字绑定）
  if (char.name !== myCharacterName.value && !isGM.value) {
    alert('只能查看自己的角色')
    return
  }
  // GM 若也要限制，可去掉 !isGM 例外；目前：玩家只能看自己，GM 可看全部（方便）
  // 若你希望 GM 也不能看别人卡，改成只判断名字：
  if (char.name !== myCharacterName.value) {
    alert('只能查看自己的角色')
    return
  }
  enterCharacter(char)
}

function backToLobby() {
  currentCharacter.value = null
  page.value = 'lobby'
}

function enterCharacter(char) {
  const charCopy = { ...char }



if (!charCopy.learnedMagic) {
  charCopy.learnedMagic = []
}
if (!Array.isArray(charCopy.languages)) {
  charCopy.languages = []
}
if (charCopy.origin_locked === undefined) charCopy.origin_locked = false
if (charCopy.profession_locked === undefined) charCopy.profession_locked = false
  // ---------- inventory 新结构 ----------
  // { items: [{ id, item_id, quantity }], equipment: { mainHand: item_id|null, ... } }
  if (!charCopy.inventory || Array.isArray(charCopy.inventory)) {
    // 兼容旧数据
    charCopy.inventory = {
      items: [],
      equipment: {
        helmet: null,
        chest: null,
        legs: null,
        mainHand: null,
        offHand: null,
        amulet: null,
        backpack: null
      }
    }
  } else {
    if (!charCopy.inventory.items) charCopy.inventory.items = []
    if (!charCopy.inventory.equipment) {
      charCopy.inventory.equipment = {
        helmet: null, chest: null, legs: null,
        mainHand: null, offHand: null, amulet: null, backpack: null
      }
    }
  }

  // ---------- skills 兼容处理（保持原来的）----------
  const defaultSkills = {
    athletics: 1, toughness: 1, voodoo: 1, intimidate: 1,
    acrobatics: 1, sleight: 1, stealth: 1, survival: 1, animal: 1,
    insight: 1, medicine: 1, perception: 1, deception: 1,
    persuasion: 1, knowledge: 1
  }
  if (!charCopy.skills) {
    charCopy.skills = { ...defaultSkills }
  } else {
    for (const key in defaultSkills) {
      if (charCopy.skills[key] === undefined || charCopy.skills[key] === null) {
        charCopy.skills[key] = defaultSkills[key]
      }
    }
  }

if (!charCopy.path) charCopy.path = ''
charCopy.abilitySkills = charCopy.ability_skills || charCopy.abilitySkills || { I: null, II: null, III: null }
if (typeof charCopy.abilitySkills !== 'object' || Array.isArray(charCopy.abilitySkills)) {
  charCopy.abilitySkills = { I: null, II: null, III: null }
}
const rawActive = charCopy.active_skills || charCopy.activeSkills || []
charCopy.activeSkills = [
  rawActive[0] || null,
  rawActive[1] || null,
  rawActive[2] || null
]
charCopy.specializations = charCopy.abilitySkills.specializations || charCopy.specializations || []
// 思维学库
charCopy.skillLibrary = charCopy.skill_library || charCopy.skillLibrary || []
if (!Array.isArray(charCopy.skillLibrary)) charCopy.skillLibrary = []
charCopy.equippedSkills = charCopy.equipped_skills || charCopy.equippedSkills || {}
charCopy.initial_skills_chosen = charCopy.initial_skills_chosen || false
  skipAutoSave = true
  currentCharacter.value = charCopy
  page.value = 'character'
  setTimeout(() => { skipAutoSave = false; syncEquippedBonuses() }, 400)
}

function viewCharacterAsGM(char) {
  if (!isGM.value) {
    alert('只有 GM 可以查看其他角色')
    return
  }
  if (!char) return
  enterCharacter(char)
}

function addItem() {
  if (!newItemName.value) {
    alert('请输入物品名称')
    return
  }
  if (!currentCharacter.value.inventory) {
    currentCharacter.value.inventory = { items: [], equipment: {} }
  }
  if (!currentCharacter.value.inventory.items) {
    currentCharacter.value.inventory.items = []
  }
  currentCharacter.value.inventory.items.push({
    id: Date.now(),
    name: newItemName.value,
    quantity: newItemQuantity.value || 1
  })
  newItemName.value = ''
  newItemQuantity.value = 1
}

function discardItem(index, all = false) {
  const items = currentCharacter.value?.inventory?.items
  if (!items || !items[index]) return
  const entry = items[index]
  const name = getItemById(entry.item_id)?.name || '该物品'
  const qty = all ? (entry.quantity || 1) : 1
  if (!confirm('确认丢弃「' + name + '」×' + qty + '？丢弃后无法撤回。')) return
  const eq = currentCharacter.value.inventory.equipment || {}
  if ((entry.quantity || 1) - qty <= 0) {
    for (const slot of Object.keys(eq)) {
      if (eq[slot] && String(eq[slot]) === String(entry.item_id)) unequipItem(slot)
    }
    items.splice(index, 1)
  } else {
    entry.quantity = (entry.quantity || 1) - qty
  }
}

let autoSaveTimer = null
let skipAutoSave = false

function randomizeAttributes() {
  if (!currentCharacter.value) return
  // 三属性之和=70，每项≥10，其中一项较高
  const high = 40 + Math.floor(Math.random() * 11) // 40~50
  const remain = 70 - high
  let low1 = 10 + Math.floor(Math.random() * (remain - 19))
  if (low1 < 10) low1 = 10
  const low2 = remain - low1
  const arr = [high, low1, low2]
  // 打乱分配
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]]
  }
  currentCharacter.value.strength = arr[0]
  currentCharacter.value.intelligence = arr[1]
  currentCharacter.value.agility = arr[2]
  alert('已随机生成属性（总和 70，单项 ≥ 10，一项较高）')
}

async function saveCharacter(silent = true) {
  if (!currentCharacter.value?.id) return
  saving.value = true
  const { error } = await supabase
    .from('characters')
    .update({
      name: currentCharacter.value.name,
      player_name: currentCharacter.value.player_name,
      class_name: currentCharacter.value.class_name,
      path: currentCharacter.value.path || '',
      level: currentCharacter.value.level,
      ability_skills: { ...(currentCharacter.value.abilitySkills || {}), specializations: currentCharacter.value.specializations || [] },
      skill_library: currentCharacter.value.skillLibrary || [],
      equipped_skills: currentCharacter.value.equippedSkills || {},
      initial_skills_chosen: currentCharacter.value.initial_skills_chosen || false,
      learned_magic: currentCharacter.value.learnedMagic || [],
      strength: currentCharacter.value.strength,
      intelligence: currentCharacter.value.intelligence,
      agility: currentCharacter.value.agility,
      strength_growth: currentCharacter.value.strength_growth,
      intelligence_growth: currentCharacter.value.intelligence_growth,
      agility_growth: currentCharacter.value.agility_growth,
      hp_current: currentCharacter.value.hp_current,
      hp_max: currentCharacter.value.hp_max,
      atk: currentCharacter.value.atk,
      def: currentCharacter.value.def,
      res: currentCharacter.value.res,
      spd: currentCharacter.value.spd,
      shd: currentCharacter.value.shd || 0,
      eva: currentCharacter.value.eva || 0,
      active_skills: [
        currentCharacter.value.activeSkills?.[0] || null,
        currentCharacter.value.activeSkills?.[1] || null,
        currentCharacter.value.activeSkills?.[2] || null
      ],
      attribute_skills: currentCharacter.value.attributeSkills,
      move_range: currentCharacter.value.move_range,
      pp: currentCharacter.value.pp,
      notes: currentCharacter.value.notes,
      inventory: currentCharacter.value.inventory,
      skills: currentCharacter.value.skills,
      gender: currentCharacter.value.gender || '',
      age: currentCharacter.value.age || null,
      origin: currentCharacter.value.origin || '',
      origin_locked: currentCharacter.value.origin_locked || false,
      profession: currentCharacter.value.profession || '',
      profession_locked: currentCharacter.value.profession_locked || false,
      languages: Array.isArray(currentCharacter.value.languages) ? currentCharacter.value.languages : [],
      alignment_a: currentCharacter.value.alignment_a || '',
      alignment_b: currentCharacter.value.alignment_b || '',
      appearance: currentCharacter.value.appearance || '',
      personality: currentCharacter.value.personality || '',
      specialization_cat: currentCharacter.value.specialization_cat || '',
      specialization_sub: currentCharacter.value.specialization_sub || '',
    })
    .eq('id', currentCharacter.value.id)
  saving.value = false
  if (error) {
    console.error('保存失败', error)
    if (!silent) alert('保存失败：' + error.message)
  }
}

function scheduleAutoSave() {
  if (skipAutoSave || page.value !== 'character' || !currentCharacter.value?.id) return
  clearTimeout(autoSaveTimer)
  autoSaveTimer = setTimeout(() => saveCharacter(true), 500)
}

watch(currentCharacter, () => scheduleAutoSave(), { deep: true })

function randInt(min, max) {
  return min + Math.floor(Math.random() * (max - min + 1))
}
function randDec(min, max, step = 0.1) {
  const n = Math.round((min + Math.random() * (max - min)) / step)
  return Math.round(n * step * 10) / 10
}
function syncClassProficiency(clsName) {
  const c = currentCharacter.value
  if (!c) return
  if (!c.skills) c.skills = {}
  const prev = c.skills._proficiencyClass || ''
  if (prev && prev !== clsName && classTemplates[prev]?.skillBonuses) {
    for (const [key, bonus] of Object.entries(classTemplates[prev].skillBonuses)) {
      c.skills[key] = (Number(c.skills[key]) || 0) - Number(bonus || 0)
    }
  }
  if (clsName && clsName !== '未选择' && prev !== clsName && classTemplates[clsName]?.skillBonuses) {
    for (const [key, bonus] of Object.entries(classTemplates[clsName].skillBonuses)) {
      c.skills[key] = (Number(c.skills[key]) || 4) + Number(bonus || 0)
    }
  }
  c.skills._proficiencyClass = clsName && clsName !== '未选择' ? clsName : ''
}
function applyClassStatDefaults(clsName) {
  const c = currentCharacter.value
  const info = classTemplates[clsName]
  if (!c || !info) return
  const rules = info.statRules || {}
  if (rules.intelligenceFixed != null) c.intelligence = rules.intelligenceFixed
  if (rules.mainGrowth != null) {
    const main = info.mainAttribute
    if (main === '力量') c.strength_growth = rules.mainGrowth
    if (main === '智力') c.intelligence_growth = rules.mainGrowth
    if (main === '敏捷') c.agility_growth = rules.mainGrowth
  }
  if (rules.secondaryGrowth != null) {
    const main = info.mainAttribute
    if (main !== '力量') c.strength_growth = rules.secondaryGrowth
    if (main !== '智力') c.intelligence_growth = rules.secondaryGrowth
    if (main !== '敏捷') c.agility_growth = rules.secondaryGrowth
  }
}
function randomizeLevel1Stats() {
  const c = currentCharacter.value
  const info = currentClassInfo.value
  if (!c || !info) return
  if ((c.level || 1) !== 1) {
    alert('只有 1 级可以随机属性')
    return
  }
  const points = 88
  const minStat = 14
  const main = info.mainAttribute
  // 88 点分配，每项至少 14
  const remain = points - minStat * 3
  const a = randInt(0, remain)
  const b = randInt(0, remain - a)
  c.strength = minStat + a
  c.intelligence = minStat + b
  c.agility = points - c.strength - c.intelligence
  const gmin = rules.secondaryGrowthMin || 1.0
  if (rules.mainGrowth != null) {
    if (main === '力量') c.strength_growth = rules.mainGrowth
    if (main === '智力') c.intelligence_growth = rules.mainGrowth
    if (main === '敏捷') c.agility_growth = rules.mainGrowth
    if (main !== '力量') c.strength_growth = rules.secondaryGrowth
    if (main !== '智力') c.intelligence_growth = rules.secondaryGrowth
    if (main !== '敏捷') c.agility_growth = rules.secondaryGrowth
  } else {
    c.strength_growth = main === '力量' ? randDec(1.6, 3.0) : randDec(gmin, 2.8)
    c.intelligence_growth = main === '智力' ? randDec(1.6, 3.0) : randDec(gmin, 2.8)
    c.agility_growth = main === '敏捷' ? randDec(1.6, 3.0) : randDec(gmin, 2.8)
  }
}
watch(
  () => currentCharacter.value && currentCharacter.value.class_name,
  (name) => {
    if (!currentCharacter.value) return
    syncClassProficiency(name)
    if (!name || name === '未选择') return
    if ((currentCharacter.value.level || 1) !== 1) return
    applyClassStatDefaults(name)
  }
)


// 根据 item_id 从物品库找到物品信息
function getItemById(itemId) {
  if (!itemId) return null
  return itemCatalog.value.find(i => i.id === itemId) || null
}

// 获取角色背包里可用于某个装备位的物品
function getEquippableItems(slot) {
  if (!currentCharacter.value?.inventory?.items) return []
  return currentCharacter.value.inventory.items
    .map(entry => {
      const item = getItemById(entry.item_id)
      return item ? { ...entry, item } : null
    })
    .filter(x => x && canEquipIn(x.item, slot))
}

// 卸下装备
function unequipItem(slot) {
  if (!currentCharacter.value?.inventory?.equipment) return
  const eq = currentCharacter.value.inventory.equipment
  if (!currentCharacter.value.inventory.gearApplied) currentCharacter.value.inventory.gearApplied = {}
  const id = eq[slot]
  if (id) applyGearDelta(getItemById(id), -1)
  eq[slot] = null
  currentCharacter.value.inventory.gearApplied[slot] = null
}


const roomBoard = computed(() => characters.value.find(c => c.name === '__room_board') || null)
function boardData() {
  const raw = roomBoard.value?.notes
  if (!raw) return { notice: '', chat: [] }
  try { return JSON.parse(raw) } catch { return { notice: '', chat: [] } }
}
const roomNotice = computed(() => boardData().notice || '')
const roomChat = computed(() => boardData().chat || [])
async function saveRoomBoard(data) {
  if (!currentSession.value) return
  const notes = JSON.stringify(data)
  if (roomBoard.value) {
    await supabase.from('characters').update({ notes }).eq('id', roomBoard.value.id)
  } else {
    await supabase.from('characters').insert({
      session_id: currentSession.value.id,
      name: '__room_board',
      player_name: '系统',
      class_name: '未选择',
      level: 1,
      notes
    })
  }
  loadCharacters()
}
async function saveNotice() {
  if (!isGM.value) return alert('只有 GM 可以发布公告')
  const data = boardData()
  data.notice = noticeDraft.value
  await saveRoomBoard(data)
  alert('公告已发布')
}
async function sendChat() {
  const textMsg = chatDraft.value.trim()
  if (!textMsg) return
  const data = boardData()
  data.chat = data.chat || []
  data.chat.push({
    name: currentCharacter.value?.name || (isGM.value ? 'GM' : '玩家'),
    text: textMsg,
    at: new Date().toLocaleString()
  })
  data.chat = data.chat.slice(-50)
  chatDraft.value = ''
  await saveRoomBoard(data)
}

function leaveRoom() {
  if (realtimeChannel) {
    supabase.removeChannel(realtimeChannel)
    realtimeChannel = null
  }
  localStorage.removeItem('rpg_session')
  page.value = 'home'
  currentSession.value = null
  characters.value = []
  currentCharacter.value = null
  message.value = ''
  joinCode.value = ''
  joinGmPassword.value = ''
}

function openMagicTable() {
  page.value = 'magic'
}

function addMagicSpell(spell, volumeTitle) {
  if (!currentCharacter.value) {
    alert('请先从角色页进入魔术表')
    return
  }
  if (!spell || !spell.name) {
    alert('无效的魔术数据')
    return
  }
  if (!currentCharacter.value.learnedMagic) {
    currentCharacter.value.learnedMagic = []
  }
  const list = currentCharacter.value.learnedMagic
  if (list.some(m => m.name === spell.name)) {
    alert('已经学会该魔术')
    return
  }
  let cap = 2
  try {
    cap = magicCollectionCapacity.value || 2
  } catch (e) {
    cap = 2
  }
  if (list.length >= cap) {
    alert('魔术收藏已满（' + cap + ' 格）')
    return
  }
  if (!confirm('确认学习魔术「' + spell.name + '」？')) {
    return
  }
  list.push({
    name: spell.name,
    type: spell.type || '',
    desc: spell.desc || '',
    volume: volumeTitle || ''
  })
  currentCharacter.value.learnedMagic = list
  alert('已添加：' + spell.name)
}

function removeMagicSpell(index) {
  if (!currentCharacter.value?.learnedMagic) return
  if (!confirm('确认移除？')) return
  currentCharacter.value.learnedMagic.splice(index, 1)
}

function openBuffTable() {
  page.value = 'buff'
}

function backToCharacter() {
  page.value = 'character'
}

onMounted(() => {
  restoreSessionFromLocal()
  loadItemCatalog()
})

async function loadItemCatalog() {
  loadingItems.value = true
  const { data, error } = await supabase
    .from('items')
    .select('*')
    .order('category')
    .order('name')
  
  if (error) {
    console.error('加载物品库失败', error)
    alert('加载物品库失败：' + error.message)
  } else {
    itemCatalog.value = data || []
    syncEquippedBonuses()
  }
  loadingItems.value = false
}

onUnmounted(() => {
  if (realtimeChannel) {
    supabase.removeChannel(realtimeChannel)
  }
})


</script>

<template>
  <!-- 首页 -->
  <div v-if="page === 'home'" style="max-width: 500px; margin: 50px auto; font-family: sans-serif;">
    <h1>跑团角色工具</h1>
    <p style="color: #666;">私用多人在线角色卡 · 解体熔炉</p>
    <hr style="margin: 30px 0;" />
    <h2>创建房间</h2>
    <div style="margin-bottom: 15px;">
      <label>房间名称：</label><br />
      <input v-model="roomName" placeholder="例如：第一次冒险" style="width: 100%; padding: 8px; margin-top: 5px;" />
    </div>
    <div style="margin-bottom: 15px;">
      <label>GM 密码（可选）：</label><br />
      <input v-model="gmPassword" type="password" placeholder="设置后只有知道密码的人是GM" style="width: 100%; padding: 8px; margin-top: 5px;" />
    </div>
    <button @click="createRoom" style="padding: 10px 20px; background: #4CAF50; color: white; border: none; cursor: pointer;">创建房间</button>
    <hr style="margin: 40px 0;" />
    <div style="margin: 24px 0; padding: 16px; border: 1px solid #c62828; border-radius: 8px; background: #ffebee;">
      <strong style="color: #c62828;">神秘事件记录簿</strong>
      <p style="margin: 8px 0; font-size: 13px; color: #b71c1c;">
        仅供 GM 编辑与保存战役（含简介、地图、敌人等）。玩家请勿进入。
      </p>
      <button type="button" @click="openBook"
          style="padding: 8px 16px; background: #c62828; color: white; border: none; border-radius: 4px; cursor: pointer;">
          进入记录簿（GM）
      </button>
    </div>
    <h2>加入房间</h2>
    <div style="margin-bottom: 15px;">
      <label>房间码：</label><br />
      <input v-model="joinCode" placeholder="输入6位房间码" style="width: 100%; padding: 8px; margin-top: 5px;" />
    </div>
    <div style="margin-bottom: 15px;">
      <label>GM 密码（可选）：</label><br />
      <input v-model="joinGmPassword" type="password" placeholder="知道密码就是GM" style="width: 100%; padding: 8px; margin-top: 5px;" />
    </div>
    <button @click="joinRoom" style="padding: 10px 20px; background: #2196F3; color: white; border: none; cursor: pointer;">加入房间</button>
    <p style="margin-top: 30px; color: #c00;">{{ message }}</p>
  </div>

      <div v-else-if="page === 'book'" style="max-width: 800px; margin: 30px auto; font-family: sans-serif; padding: 0 20px 40px;">
    <div style="padding: 12px 14px; background: #ffebee; border: 1px solid #e57373; border-radius: 8px; margin-bottom: 20px;">
      <strong style="color: #c62828;">玩家勿入</strong>
      <span style="margin-left: 8px; font-size: 14px; color: #b71c1c;">
        本页为 GM 专用神秘事件记录簿，用于编写与保存战役，请玩家不要进入或修改。
      </span>
    </div>

    <div style="display: flex; justify-content: space-between; align-items: center;">
      <h1>神秘事件记录簿</h1>
      <button type="button" @click="page = 'home'" style="padding: 8px 14px;">返回首页</button>
    </div>

    <!-- 列表 -->
    <div v-if="!editingBook">
      <button type="button" @click="startNewBook"
              style="margin: 16px 0; padding: 8px 16px; background: #3949ab; color: white; border: none; border-radius: 4px; cursor: pointer;">
        新建事件
      </button>
      <div v-if="bookList.length === 0" style="color: #888;">暂无保存的事件</div>
      <div v-for="item in bookList" :key="item.id"
           style="border: 1px solid #ddd; border-radius: 8px; padding: 14px; margin-bottom: 10px;">
        <strong>{{ item.title }}</strong>
        <div style="font-size: 13px; color: #666; margin-top: 6px;">
          {{ item.client || '—' }} ｜ {{ item.location || '—' }} ｜ {{ item.mission_type || '—' }}
        </div>
        <div style="margin-top: 10px; display: flex; gap: 8px;">
          <button type="button" @click="editBookItem(item)" style="padding: 4px 10px; cursor: pointer;">编辑</button>
          <button type="button" @click="deleteBookItem(item)" style="padding: 4px 10px; cursor: pointer; color: #c62828;">删除</button>
        </div>
      </div>
    </div>

    <!-- 编辑表单 -->
    <div v-else style="margin-top: 16px;">
      <h2>{{ editingBook.id ? '编辑事件' : '新建事件' }}</h2>
      <div style="margin-bottom: 8px;">
        <label>标题</label><br />
        <input v-model="bookForm.title" style="width: 100%; padding: 8px; box-sizing: border-box;" />
      </div>
      <div style="margin-bottom: 8px;">
        <label>委托人</label><br />
        <input v-model="bookForm.client" style="width: 100%; padding: 8px; box-sizing: border-box;" />
      </div>
      <div style="margin-bottom: 8px;">
        <label>地点</label><br />
        <input v-model="bookForm.location" style="width: 100%; padding: 8px; box-sizing: border-box;" />
      </div>
      <div style="margin-bottom: 8px;">
        <label>委托类型</label><br />
        <input v-model="bookForm.mission_type" style="width: 100%; padding: 8px; box-sizing: border-box;" />
      </div>
      <div style="margin-bottom: 8px;">
        <label>事件简述</label><br />
        <textarea v-model="bookForm.summary" rows="5" style="width: 100%; padding: 8px; box-sizing: border-box;"></textarea>
      </div>
      <div style="display: flex; gap: 8px;">
        <button type="button" @click="saveBookItem"
                style="padding: 8px 16px; background: #3949ab; color: white; border: none; border-radius: 4px; cursor: pointer;">保存</button>
        <button type="button" @click="editingBook = null; loadBookList()" style="padding: 8px 16px;">返回列表</button>
            <div v-if="editingBook.id" style="margin-top: 24px; border-top: 1px solid #ddd; padding-top: 16px;">
        <h3>地图节点（最多 4 层；每一层可单独设置是否对玩家公开）</h3>

        <button type="button" @click="beginAddRoot"
                style="margin-bottom: 12px; padding: 6px 12px; cursor: pointer;">
          + 新建顶层节点
        </button>

              <div v-if="editingBook.id" style="margin-top: 28px; border-top: 1px solid #ddd; padding-top: 16px;">
        <h3>预置战场地图</h3>
        <p style="font-size: 13px; color: #666;">提前编辑本战役会用到的战场地图。开本局时可选用。</p>
        <button type="button" @click="startNewBookMap" style="margin: 8px 0; padding: 6px 12px; cursor: pointer;">+ 新建地图</button>
        <div v-if="editingBookMap" style="padding: 12px; background: #e8f5e9; border-radius: 8px; margin-bottom: 12px;">
          <input v-model="bookMapForm.name" placeholder="地图名称" style="width: 100%; padding: 6px; margin-bottom: 6px; box-sizing: border-box;" />
          <div style="display: flex; gap: 8px; margin-bottom: 6px;">
            <label>宽 <input type="number" v-model.number="bookMapForm.width" min="5" max="20" style="width: 60px;" /></label>
            <label>高 <input type="number" v-model.number="bookMapForm.height" min="5" max="20" style="width: 60px;" /></label>
            <span style="font-size: 12px; color: #666;">（战斗地图默认 10×10）</span>
          </div>
          <textarea v-model="bookMapForm.notes" rows="2" placeholder="备注" style="width: 100%; padding: 6px; box-sizing: border-box;"></textarea>
          <div style="margin: 8px 0; display: flex; gap: 6px; flex-wrap: wrap;">
            <button type="button" @click="bookMapEditorMode = bookMapEditorMode === 'obstacle' ? '' : 'obstacle'"
                    :style="{ background: bookMapEditorMode === 'obstacle' ? '#ff9800' : '#fff', border: '1px solid #ff9800', padding: '4px 8px' }">障碍</button>
            <button type="button" @click="bookMapEditorMode = bookMapEditorMode === 'summon' ? '' : 'summon'"
                    :style="{ background: bookMapEditorMode === 'summon' ? '#7b1fa2' : '#fff', color: bookMapEditorMode === 'summon' ? 'white' : '#7b1fa2', border: '1px solid #7b1fa2', padding: '4px 8px' }">召唤物</button>
            <button type="button" @click="bookMapEditorMode = bookMapEditorMode === 'playerSpawn' ? '' : 'playerSpawn'"
                    :style="{ background: bookMapEditorMode === 'playerSpawn' ? '#4CAF50' : '#fff', color: bookMapEditorMode === 'playerSpawn' ? 'white' : '#4CAF50', border: '1px solid #4CAF50', padding: '4px 8px' }">玩家出生点</button>
            <button type="button" @click="bookMapEditorMode = bookMapEditorMode === 'enemySpawn' ? '' : 'enemySpawn'"
                    :style="{ background: bookMapEditorMode === 'enemySpawn' ? '#f44336' : '#fff', color: bookMapEditorMode === 'enemySpawn' ? 'white' : '#f44336', border: '1px solid #f44336', padding: '4px 8px' }">敌人出生点</button>
            <span v-if="bookMapEditorMode" style="font-size: 12px; color: #666;">点击格子放置（再点取消）</span>
          </div>
          <div style="display: grid; gap: 1px; background: #ccc; width: fit-content;" :style="{ gridTemplateColumns: 'repeat(' + (bookMapForm.width || 10) + ', 20px)' }">
            <div v-for="i in (bookMapForm.width || 10) * (bookMapForm.height || 10)" :key="i"
                 @click="placeBookMapToken((i - 1) % (bookMapForm.width || 10), Math.floor((i - 1) / (bookMapForm.width || 10)))"
                 :style="{
                   width: '20px', height: '20px', cursor: 'pointer',
                   background: bookMapTokenAt((i - 1) % (bookMapForm.width || 10), Math.floor((i - 1) / (bookMapForm.width || 10)))
                     ? (bookMapTokenAt((i - 1) % (bookMapForm.width || 10), Math.floor((i - 1) / (bookMapForm.width || 10))).kind === 'obstacle' ? '#ff9800'
                       : bookMapTokenAt((i - 1) % (bookMapForm.width || 10), Math.floor((i - 1) / (bookMapForm.width || 10))).kind === 'summon' ? '#7b1fa2'
                       : bookMapTokenAt((i - 1) % (bookMapForm.width || 10), Math.floor((i - 1) / (bookMapForm.width || 10))).kind === 'playerSpawn' ? '#4CAF50'
                       : '#f44336')
                     : '#fff'
                 }"
                 :title="bookMapTokenAt((i - 1) % (bookMapForm.width || 10), Math.floor((i - 1) / (bookMapForm.width || 10)))?.label || ''"
            ></div>
          </div>
          <div style="margin-top: 8px;">
            <button type="button" @click="saveBookMap" style="padding: 6px 12px; background: #2e7d32; color: white; border: none; border-radius: 4px; cursor: pointer;">保存地图</button>
            <button type="button" @click="editingBookMap = null" style="padding: 6px 12px; margin-left: 6px;">取消</button>
          </div>
        </div>
        <div v-for="m in bookMaps" :key="m.id" style="display: flex; justify-content: space-between; align-items: center; padding: 8px; border: 1px solid #ddd; border-radius: 6px; margin-bottom: 6px;">
          <span>{{ m.name }}（{{ m.width }}×{{ m.height }}）</span>
          <span>
            <button type="button" @click="editingBookMap = m; bookMapForm = { name: m.name, width: m.width, height: m.height, notes: m.notes || '', tokens: m.tokens || [] }" style="padding: 4px 8px; cursor: pointer;">编辑</button>
            <button type="button" @click="deleteBookMap(m)" style="padding: 4px 8px; color: #c62828; cursor: pointer;">删除</button>
          </span>
        </div>

        <h3>本战役空想种</h3>
        <p style="font-size: 13px; color: #666;">先在图鉴中创建，再按分类「选用」进本战役。开本局时会复制到本局。</p>

        <div style="margin: 12px 0;">
          <button type="button" @click="startNewPhantasm" style="padding: 6px 12px; cursor: pointer; margin-right: 8px;">新建空想种（图鉴）</button>
          <button type="button" @click="showPhantasmLib = !showPhantasmLib; loadPhantasmList()" style="padding: 6px 12px; cursor: pointer;">
            {{ showPhantasmLib ? '收起图鉴' : '从图鉴选用' }}
          </button>
        </div>

        <!-- 编辑图鉴表单 -->
        <div v-if="editingPhantasm" style="padding: 14px; background: #fff3e0; border-radius: 8px; margin-bottom: 16px;">
          <h4>{{ editingPhantasm.id ? '编辑空想种' : '新建空想种' }}</h4>
          <input v-model="phantasmForm.name" placeholder="名称" style="width: 100%; padding: 8px; margin-bottom: 6px; box-sizing: border-box;" />
          <select v-model="phantasmForm.category" style="width: 100%; padding: 8px; margin-bottom: 8px;">
            <option>常规</option>
            <option>难敌</option>
            <option>Boss</option>
          </select>
          <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-bottom: 8px;">
            <label>HP <input type="number" v-model.number="phantasmForm.hp" style="width: 100%;" /></label>
            <label>ATK <input type="number" v-model.number="phantasmForm.atk" style="width: 100%;" /></label>
            <label>SPD <input type="number" v-model.number="phantasmForm.spd" style="width: 100%;" /></label>
            <label>DEF <input type="number" v-model.number="phantasmForm.def" style="width: 100%;" /></label>
            <label>RES <input type="number" v-model.number="phantasmForm.res" style="width: 100%;" /></label>
            <label>EVA <input type="number" v-model.number="phantasmForm.eva" style="width: 100%;" /></label>
            <label>攻击距离 <input type="number" v-model.number="phantasmForm.attack_range" style="width: 100%;" /></label>
            <label>移动格 <input type="number" v-model.number="phantasmForm.move_range" style="width: 100%;" /></label>
          </div>
          <input v-model="phantasmForm.token_url" placeholder="TOKEN 图片 URL（可空）" style="width: 100%; padding: 8px; margin-bottom: 6px; box-sizing: border-box;" />
          <textarea v-model="phantasmForm.notes" rows="2" placeholder="备注" style="width: 100%; padding: 8px; margin-bottom: 8px; box-sizing: border-box;"></textarea>

          <strong>主动技能</strong>
          <div v-for="(s, i) in phantasmForm.active_skills" :key="'a'+i" style="margin: 6px 0; padding: 8px; background: #fff; border-radius: 4px;">
            <input v-model="s.name" placeholder="技能名" style="width: 100%; margin-bottom: 4px;" />
            <input type="number" v-model.number="s.cost" placeholder="消耗 AP" style="width: 100px; margin-bottom: 4px;" />
            <textarea v-model="s.desc" rows="2" placeholder="效果" style="width: 100%;"></textarea>
            <button type="button" @click="removeActiveSkill(i)">删此栏</button>
          </div>
          <button type="button" @click="addActiveSkill">+ 主动技能栏</button>

          <div style="margin-top: 12px;">
            <strong>被动技能</strong>
            <div v-for="(s, i) in phantasmForm.passive_skills" :key="'p'+i" style="margin: 6px 0; padding: 8px; background: #f3e5f5; border-radius: 4px;">
              <input v-model="s.name" placeholder="技能名" style="width: 100%; margin-bottom: 4px;" />
              <textarea v-model="s.desc" rows="2" placeholder="效果" style="width: 100%;"></textarea>
              <button type="button" @click="removePassiveSkill(i)">删此栏</button>
            </div>
            <button type="button" @click="addPassiveSkill">+ 被动技能栏</button>
          </div>

          <div style="margin-top: 12px;">
            <button type="button" @click="savePhantasmItem" style="padding: 8px 16px; background: #e65100; color: #fff; border: none; border-radius: 4px;">保存到图鉴</button>
            <button type="button" @click="editingPhantasm = null">取消</button>
          </div>
        </div>

        <!-- 图鉴选用 -->
        <div v-if="showPhantasmLib" style="padding: 12px; background: #f5f5f5; border-radius: 8px; margin-bottom: 16px;">
          <div v-for="cat in ['常规','难敌','Boss']" :key="cat" style="margin-bottom: 12px;">
            <strong>{{ cat }}</strong>
            <div v-if="!phantasmsByCategory(phantasmList, cat).length" style="color:#aaa; font-size:13px;">暂无</div>
            <div v-for="p in phantasmsByCategory(phantasmList, cat)" :key="p.id"
                 style="display:flex; justify-content:space-between; align-items:center; padding:6px 0; border-bottom:1px solid #eee;">
              <span>{{ p.name }}　HP{{ p.hp }} / ATK{{ p.atk }}</span>
              <span>
                <button type="button" @click="editPhantasmItem(p)">编辑</button>
                <button type="button" @click="addPhantasmToBook(p.id)">选用到本战役</button>
                <button type="button" @click="deletePhantasmItem(p)" style="color:#c62828;">删图鉴</button>
              </span>
            </div>
          </div>
        </div>

        <!-- 本战役已选用 -->
        <div v-for="cat in ['常规','难敌','Boss']" :key="'sel'+cat" style="margin-top: 10px;">
          <strong>{{ cat }}（本战役）</strong>
          <div v-if="!phantasmsByCategory(bookPhantasms, cat).length" style="color:#aaa; font-size:13px;">未选用</div>
          <div v-for="p in phantasmsByCategory(bookPhantasms, cat)" :key="p.linkId"
               style="display:flex; justify-content:space-between; padding:6px 0;">
            <span>{{ p.name }}</span>
            <button type="button" @click="removePhantasmFromBook(p.linkId)">从本战役移除</button>
          </div>
        </div>
      </div>

        <div v-if="bookNodes.length === 0" style="color: #888; margin-bottom: 12px;">暂无节点</div>

        <div
          v-for="n in bookNodes"
          :key="n.id"
          style="padding: 10px; margin: 8px 0; background: #f5f5f5; border-radius: 6px; border-left: 4px solid #3949ab;"
        >
          <div>
            <strong>{{ n.name }}</strong>
            <span style="font-size: 12px; color: #888; margin-left: 8px;">
              第 {{ nodeDepthLabel(n) }} 层 · {{ parentName(n) }} ·
              {{ n.visible_to_players ? '对玩家公开' : '仅 GM' }}
            </span>
          </div>
          <div style="font-size: 13px; color: #555; margin: 6px 0;">{{ parseShopFromDescription(n.description || '').description }}</div>
          <div style="display: flex; gap: 8px; flex-wrap: wrap;">
            <button type="button" @click="beginEditNode(n)">编辑此节点</button>
            <button type="button" @click="beginAddChild(n)">在此节点下加子节点</button>
            <button type="button" @click="deleteBookNode(n)" style="color: #c62828;">删除</button>
          </div>
        </div>

        <div style="margin-top: 16px; padding: 14px; background: #e8eaf6; border-radius: 8px;">
          <h4 style="margin-top: 0;">
            {{ editingNodeId ? '编辑节点' : (nodeForm.parent_id ? '新建子节点' : '新建顶层节点') }}
          </h4>
          <p v-if="nodeForm.parent_id" style="font-size: 13px; color: #555;">
            父节点：{{ bookNodes.find(x => x.id === nodeForm.parent_id)?.name || '—' }}
          </p>

          <input
            v-model="nodeForm.name"
            placeholder="节点名称"
            style="width: 100%; padding: 8px; margin-bottom: 6px; box-sizing: border-box;"
          />
          <textarea
            v-model="nodeForm.description"
            placeholder="文字描述"
            rows="3"
            style="width: 100%; padding: 8px; margin-bottom: 6px; box-sizing: border-box;"
          ></textarea>
          <input
            v-model="nodeForm.image_url"
            placeholder="背景图 URL"
            style="width: 100%; padding: 8px; margin-bottom: 6px; box-sizing: border-box;"
          />

          <label style="display: flex; align-items: center; gap: 8px; margin: 8px 0;">
            <input type="checkbox" v-model="nodeForm.visible_to_players" />
            对玩家公开此节点（取消勾选则玩家看到「未知区域」）
          </label>
          <label style="display: flex; align-items: center; gap: 8px; margin: 8px 0;">
            <input type="checkbox" v-model="nodeForm.node_type" true-value="shop" false-value="normal" />
            这是商店节点
          </label>
          <div v-if="nodeForm.node_type === 'shop'" style="margin: 10px 0; padding: 10px; background: #fff; border-radius: 6px;">
            <strong>商店商品</strong>
            <div v-for="(si, idx) in nodeForm.shop_items" :key="idx" style="display: flex; gap: 6px; margin: 6px 0; align-items: center;">
              <select v-model="si.item_id" style="flex: 2; padding: 6px;">
                <option value="">选择物品</option>
                <option v-for="it in itemCatalog" :key="it.id" :value="it.id">{{ it.name }}</option>
              </select>
              <input type="number" v-model.number="si.price" placeholder="价格" style="width: 80px; padding: 6px;" />
              <button type="button" @click="nodeForm.shop_items.splice(idx, 1)" style="color: #c62828;">删</button>
            </div>
            <button type="button" @click="if (!nodeForm.shop_items) nodeForm.shop_items = []; nodeForm.shop_items.push({ item_id: '', price: 0 })" style="margin-top: 6px; padding: 4px 10px;">+ 添加商品</button>
          </div>

          <div style="display: flex; gap: 8px; margin-top: 8px;">
            <button
              type="button"
              @click="saveBookNode(editingBook.id)"
              style="padding: 8px 16px; background: #3949ab; color: white; border: none; border-radius: 4px; cursor: pointer;"
            >
              保存节点
            </button>
            <button type="button" @click="resetNodeForm(null)">清空表单</button>
          </div>
        </div>
      </div>

      <p v-else style="margin-top: 16px; color: #888;">请先保存事件，再添加地图节点</p>  
      </div>

      <!-- 地图节点：仅已保存的事件 -->
      <div v-if="editingBook.id" style="margin-top: 24px; border-top: 1px solid #ddd; padding-top: 16px;">
        <h3>地图节点（最多 4 层）</h3>
        <div v-for="n in bookNodes" :key="n.id" style="padding: 8px; margin: 6px 0; background: #f5f5f5; border-radius: 6px;">
          <strong>{{ n.name }}</strong>
          <span style="font-size: 12px; color: #888; margin-left: 8px;">
            {{ n.visible_to_players ? '对玩家公开' : '仅 GM' }}
            {{ n.parent_id ? '（子节点）' : '（顶层）' }}
            {{ (n.node_type === 'shop' || (n.description || '').includes('---SHOP---')) ? ' · 商店' : '' }}
          </span>
          <div style="font-size: 13px; color: #555;">{{ parseShopFromDescription(n.description || '').description }}</div>
          <button type="button" @click="nodeForm.parent_id = n.id; editingNodeId = null">加子节点</button>
          <button type="button" @click="beginEditNode(n)">编辑</button>
          <button type="button" @click="deleteBookNode(n)">删除</button>
        </div>
        <h4>{{ editingNodeId ? '编辑节点' : '新节点' }}</h4>
        <input v-model="nodeForm.name" placeholder="节点名称" style="width: 100%; padding: 8px; margin-bottom: 6px;" />
        <textarea v-model="nodeForm.description" placeholder="文字描述" rows="3" style="width: 100%; padding: 8px; margin-bottom: 6px;"></textarea>
        <input v-model="nodeForm.image_url" placeholder="背景图 URL" style="width: 100%; padding: 8px; margin-bottom: 6px;" />
        <label>
          <input type="checkbox" v-model="nodeForm.visible_to_players" /> 对玩家公开
        </label>
        <label style="display: flex; align-items: center; gap: 8px; margin: 8px 0;">
          <input type="checkbox" v-model="nodeForm.node_type" true-value="shop" false-value="normal" />
          这是商店节点
        </label>
        <div v-if="nodeForm.node_type === 'shop'" style="margin: 10px 0; padding: 10px; background: #fff; border-radius: 6px;">
          <strong>商店商品</strong>
          <div v-for="(si, idx) in (nodeForm.shop_items || [])" :key="idx" style="display: flex; gap: 6px; margin: 6px 0; align-items: center;">
            <select v-model="si.item_id" style="flex: 2; padding: 6px;">
              <option value="">选择物品</option>
              <option v-for="it in itemCatalog" :key="it.id" :value="it.id">{{ it.name }}</option>
            </select>
            <input type="number" v-model.number="si.price" placeholder="价格" style="width: 80px; padding: 6px;" />
            <button type="button" @click="nodeForm.shop_items.splice(idx, 1)" style="color: #c62828;">删</button>
          </div>
          <button type="button" @click="if (!nodeForm.shop_items) nodeForm.shop_items = []; nodeForm.shop_items.push({ item_id: '', price: 0 })" style="margin-top: 6px; padding: 4px 10px;">+ 添加商品</button>
        </div>
        <div style="margin-top: 8px;">
          <button type="button" @click="saveBookNode(editingBook.id)">保存节点</button>
        </div>
      </div>
      <p v-else style="margin-top: 16px; color: #888;">请先保存事件，再添加地图节点</p>
    </div>
  </div>

  <!-- 角色列表页 -->
  <div v-else-if="page === 'room'" style="max-width: 800px; margin: 30px auto; font-family: sans-serif; padding: 0 20px;">
    <div style="display: flex; justify-content: space-between; align-items: center;">
      <div>
        <h1>{{ currentSession?.name }}</h1>
        <p>房间码：<strong>{{ currentSession?.code }}</strong>　|　{{ isGM ? '你是 GM' : '你是玩家' }}</p>
      </div>
      <button @click="leaveRoom" style="padding: 8px 16px;">退出房间</button>
    </div>
    <hr style="margin: 20px 0;" />
    <!-- GM 发放物品 -->
<div v-if="isGM" style="margin: 20px 0; padding: 16px; background: #fff3e0; border: 1px solid #ffb74d; border-radius: 8px;">
  <div style="display: flex; justify-content: space-between; align-items: center;">
    <strong style="color: #e65100;">GM 功能：发放物品</strong>
    <button @click="showGrantPanel = !showGrantPanel" style="padding: 6px 12px; background: #ff9800; color: white; border: none; border-radius: 4px; cursor: pointer;">
      {{ showGrantPanel ? '收起' : '打开' }}
    </button>
  </div>
  <div v-if="showGrantPanel" style="margin-top: 14px; display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-end;">
    <div>
      <label style="font-size: 13px; color: #666;">目标角色</label><br />
      <select v-model="grantTargetId" style="padding: 8px; min-width: 160px;">
        <option value="">选择角色</option>
        <option v-for="c in characters.filter(x => x.name !== '__room_board')" :key="c.id" :value="c.id">
          {{ c.name }}（{{ c.player_name || '未知玩家' }}）
        </option>
      </select>
    </div>
   <div style="min-width: 260px; flex: 1;">
  <label style="font-size: 13px; color: #666;">物品</label>

  <!-- 已选中的物品显示 -->
  <div v-if="grantItemId" style="margin-top: 6px; padding: 8px 10px; background: #fff8e1; border-radius: 6px; display: flex; justify-content: space-between; align-items: center;">
    <span>
      <strong>{{ getItemById(grantItemId)?.name }}</strong>
      <span style="color: #888; margin-left: 6px; font-size: 13px;">
        {{ getItemById(grantItemId)?.category }} · {{ getItemById(grantItemId)?.sub_type }}
      </span>
    </span>
    <button @click="grantItemId = ''" style="padding: 2px 8px; font-size: 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;">
      清除
    </button>
  </div>

  <!-- 未选择时显示分类树 -->
  <div v-else style="margin-top: 6px; border: 1px solid #e0e0e0; border-radius: 6px; max-height: 360px; overflow-y: auto;">
  <div v-for="top in grantCategories" :key="top">
    <!-- 第一层：武器 / 防具 / 素材 ... -->
    <div @click="toggleGrantCategory(top)"
         style="padding: 8px 12px; background: #f5f5f5; cursor: pointer; display: flex; justify-content: space-between; border-bottom: 1px solid #eee; user-select: none;">
      <span style="font-weight: 600;">{{ top }}</span>
      <span style="color: #888;">{{ grantExpandedCategory === top ? '▲' : '▼' }}</span>
    </div>

    <div v-show="grantExpandedCategory === top" style="background: #fafafa;">
      <!-- 第二层：刀剑 / 头盔 / 常见素材 ... -->
      <div v-for="mid in getWeaponTypes(top)" :key="mid">
        <div @click.stop="toggleGrantWeaponType(mid)"
             style="padding: 6px 12px 6px 20px; cursor: pointer; display: flex; justify-content: space-between; border-bottom: 1px solid #f0f0f0; font-size: 13px; color: #444; user-select: none;">
          <span>{{ mid }}</span>
          <span style="color: #aaa;">{{ grantExpandedWeaponType === mid ? '▲' : '▼' }}</span>
        </div>

        <div v-show="grantExpandedWeaponType === mid" style="background: #fff;">
          <!-- 第三层：具体小类 -->
          <div v-for="sub in getSubTypesByCategory(top, mid)" :key="sub">
            <div @click.stop="toggleGrantSubType(sub)"
                 style="padding: 5px 12px 5px 36px; cursor: pointer; display: flex; justify-content: space-between; border-bottom: 1px solid #f5f5f5; font-size: 12px; color: #666; user-select: none;">
              <span>{{ sub }}</span>
              <span style="color: #ccc;">{{ grantExpandedSubType === sub ? '▲' : '▼' }}</span>
            </div>

            <!-- 第四层：具体物品 -->
            <div v-show="grantExpandedSubType === sub" style="background: #fafafa;">
              <div v-if="getItemsByCategoryAndSub(top, mid, sub).length === 0"
     style="padding: 4px 12px 4px 48px; font-size: 12px; color: #bbb;">
  （暂无物品）
</div>
              <div v-for="item in getItemsByCategoryAndSub(top, mid, sub)" :key="item.id"
     @click.stop="selectGrantItem(item.id)"
     style="padding: 5px 12px 5px 48px; cursor: pointer; border-bottom: 1px solid #f0f0f0; font-size: 13px;">
  {{ item.name }}
</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
</div>
    <div>
      <label style="font-size: 13px; color: #666;">数量</label><br />
      <input type="number" v-model.number="grantQuantity" min="1" style="padding: 8px; width: 80px;" />
    </div>
    <button @click="grantItemToCharacter" style="padding: 8px 18px; background: #e65100; color: white; border: none; border-radius: 4px; cursor: pointer;">
      确认发放
    </button>
  </div>
</div>
 
    <!-- 用角色名进入（所有人可见，在 GM 面板外面） -->
    <div style="margin: 20px 0; padding: 14px; background: #e3f2fd; border-radius: 8px;">
      <strong>用角色名进入（重新打开网页时）</strong>
      <div style="display: flex; gap: 10px; margin-top: 10px; flex-wrap: wrap;">
        <input v-model="claimNameInput" placeholder="输入你的角色名"
               style="padding: 8px; flex: 1; min-width: 160px;" />
        <button @click="claimByName"
                style="padding: 8px 16px; background: #1976d2; color: white; border: none; border-radius: 4px; cursor: pointer;">
          进入
        </button>
      </div>
      <p v-if="myCharacterName" style="margin: 8px 0 0; font-size: 13px; color: #555;">
        本机上次绑定：{{ myCharacterName }}
      </p>
    </div>

    <!-- GM 清空职业 -->
<div v-if="isGM" style="margin: 12px 0; padding: 12px; background: #ffebee; border: 1px solid #ef9a9a; border-radius: 8px; display: flex; align-items: center; gap: 12px; flex-wrap: wrap;">
  <strong style="color: #c62828;">清空玩家职业</strong>
  <select v-model="grantSkillTargetId" style="padding: 6px; min-width: 160px;">
    <option value="">选择角色</option>
    <option v-for="c in characters.filter(x => x.name !== '__room_board')" :key="c.id" :value="c.id">
      {{ c.name }}（{{ c.profession || '无职业' }}）
    </option>
  </select>
  <button @click="clearPlayerProfession" style="padding: 6px 16px; background: #c62828; color: white; border: none; border-radius: 4px; cursor: pointer;">
    清空职业
  </button>
</div>
    <!-- GM 发放技能到学库 -->
<div v-if="isGM" style="margin: 20px 0; padding: 16px; background: #e8f5e9; border: 1px solid #81c784; border-radius: 8px;">
  <div style="display: flex; justify-content: space-between; align-items: center;">
    <strong style="color: #2e7d32;">GM 功能：发放技能到学库</strong>
    <button @click="showSkillGrant = !showSkillGrant" style="padding: 6px 12px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer;">
      {{ showSkillGrant ? '收起' : '打开' }}
    </button>
  </div>
  <div v-if="showSkillGrant" style="margin-top: 14px; display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-end;">
    <div>
      <label style="font-size: 13px; color: #666;">目标角色</label><br />
      <select v-model="grantSkillTargetId" style="padding: 8px; min-width: 160px;">
        <option value="">选择角色</option>
        <option v-for="c in characters.filter(x => x.name !== '__room_board')" :key="c.id" :value="c.id">
          {{ c.name }}
        </option>
      </select>
    </div>
    <div>
      <label style="font-size: 13px; color: #666;">类型</label><br />
      <select v-model="grantSkillType" style="padding: 8px;">
        <option value="magic">魔术</option>
        <option value="contract">契约</option>
        <option value="voodoo">巫毒</option>
      </select>
    </div>
    <div>
      <label style="font-size: 13px; color: #666;">技能</label><br />
      <select v-model="grantSkillName" style="padding: 8px; min-width: 180px;">
        <option value="">选择</option>
        <option v-for="m in (grantSkillType === 'magic' ? magicCatalog : grantSkillType === 'contract' ? contractCatalog : voodooCatalog)" :key="m.name" :value="m.name">
          {{ m.name }}{{ m.initial ? '' : '（GM发放）' }}
        </option>
      </select>
    </div>
    <button @click="grantSkillToLibrary" style="padding: 8px 18px; background: #2e7d32; color: white; border: none; border-radius: 4px; cursor: pointer;">
      发放到学库
    </button>
    <button @click="clearPlayerProfession" style="padding: 8px 18px; background: #c62828; color: white; border: none; border-radius: 4px; cursor: pointer;">
      清空职业
    </button>
  </div>
</div>
        <h2>角色列表</h2>
    <div v-if="characters.length === 0" style="color: #888; margin: 20px 0;">目前还没有角色，创建一个吧。</div>
    <div
      v-for="char in characters.filter(x => x.name !== '__room_board')"
      :key="char.id"
      style="border: 1px solid #ddd; padding: 15px; margin-bottom: 10px; border-radius: 8px; display: flex; justify-content: space-between; align-items: center;"
    >
      <div>
        <strong style="font-size: 18px;">{{ char.name }}</strong>
        <span style="color: #666; margin-left: 10px;">（{{ char.player_name }}）</span>
        <span v-if="char.is_locked" style="margin-left: 8px; font-size: 12px; color: #e65100;">使用中</span>
        <div style="font-size: 14px; color: #888; margin-top: 4px;">
          职业：{{ char.class_name || '未选择' }}　|　等级：{{ char.level || 1 }}
        </div>
      </div>
      <div style="display: flex; gap: 8px; align-items: center; flex-wrap: wrap;">
        <button
          v-if="isGM"
          type="button"
          @click="viewCharacterAsGM(char)"
          style="padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;"
        >查看</button>
        <button
          v-if="!char.is_locked || char.locked_name === myCharacterName || char.name === myCharacterName"
          type="button"
          @click="claimAndEnterCharacter(char)"
          style="padding: 6px 12px; background: #2196F3; color: white; border: none; border-radius: 4px; cursor: pointer;"
        >扮演角色</button>
        <span v-else style="font-size: 13px; color: #999;">已被扮演</span>
        <button
          v-if="isGM && char.is_locked"
          type="button"
          @click="unlockCharacter(char)"
          style="padding: 6px 12px; background: #ff9800; color: white; border: none; border-radius: 4px; cursor: pointer;"
        >解除锁定</button>
      </div>
    </div>
    <hr style="margin: 30px 0;" />
    <h3>创建新角色</h3>
    <div style="display: flex; gap: 10px; margin-top: 10px; flex-wrap: wrap;">
      <input v-model="newCharacterName" placeholder="角色名" style="padding: 8px; flex: 1; min-width: 150px;" />
      <input v-model="newPlayerName" placeholder="玩家昵称（可选）" style="padding: 8px; flex: 1; min-width: 150px;" />
      <button @click="createCharacter" style="padding: 8px 20px; background: #4CAF50; color: white; border: none; cursor: pointer;">创建角色</button>
    </div>
  </div>

  <!-- 大厅页 -->
  <div v-else-if="page === 'lobby'" style="max-width: 900px; margin: 30px auto; font-family: sans-serif; padding: 0 20px;">
    <div style="display: flex; justify-content: space-between; align-items: center;">
      <div>
        <h1>大厅</h1>
        <p>
          房间：<strong>{{ currentSession?.name }}</strong>
          （{{ currentSession?.code }}）
          ｜ {{ isGM ? 'GM' : '玩家' }}
          ｜ 你的角色：<strong>{{ myCharacterName || '未绑定' }}</strong>
        </p>
      </div>
      <div style="display: flex; gap: 8px;">
        <button v-if="isGM" type="button" @click="page = 'room'" style="padding: 8px 14px;">房间管理</button>
        <button type="button" @click="leaveRoom" style="padding: 8px 14px;">退出房间</button>
      </div>
    </div>
    <hr style="margin: 20px 0;" />

    <div v-if="isGM && currentMission" style="margin-bottom: 20px; padding: 16px; border: 1px solid #bf360c; border-radius: 10px; background: #fbe9e7;">
      <strong style="color: #bf360c;">本局空想种</strong>
      <div v-if="!missionPhantasms.length" style="margin-top: 8px; color: #888;">本局未复制到空想种</div>
      <div v-for="cat in ['常规','难敌','Boss']" :key="'m'+cat" style="margin-top: 10px;">
        <div style="font-weight: bold; font-size: 14px;">{{ cat }}</div>
        <div v-for="e in phantasmsByCategory(missionPhantasms, cat)" :key="e.id"
             style="padding: 8px; margin: 6px 0; background: #fff; border-radius: 6px; font-size: 13px;">
          <strong>{{ e.name }}</strong>
          <span style="color:#666; margin-left:8px;">HP {{ e.hp_current }}/{{ e.hp }}　ATK {{ e.atk }}　SPD {{ e.spd }}</span>
        </div>
      </div>
    </div>

        <!-- 神秘事件（本局） -->
    <div style="margin-bottom: 20px; padding: 16px; border: 1px solid #5c6bc0; border-radius: 10px; background: #e8eaf6;">
      <strong style="color: #3949ab;">神秘事件（本局）</strong>

      <div v-if="currentMission" style="margin-top: 12px;">
        <div style="font-size: 18px; font-weight: bold;">{{ currentMission.title }}</div>
        <div style="font-size: 14px; margin-top: 8px; line-height: 1.6;">
          <div>委托人：{{ currentMission.client || '—' }}</div>
          <div>地点：{{ currentMission.location || '—' }}</div>
          <div>委托类型：{{ currentMission.mission_type || '—' }}</div>
          <div style="margin-top: 6px; white-space: pre-wrap;">{{ currentMission.summary || '—' }}</div>
        </div>
        <button
          v-if="isGM"
          type="button"
          @click="completeMission"
          style="margin-top: 10px; padding: 6px 12px; cursor: pointer;"
        >
          结束本局
        </button>
                <button
          v-if="isGM"
          type="button"
          @click="enterBattle"
          style="margin-left: 8px; padding: 6px 12px; cursor: pointer;"
        >进入战斗地图</button>
        <div v-if="showMapSelect && isGM" style="margin-top: 12px; padding: 12px; background: #fff; border-radius: 6px; border: 1px solid #ccc;">
          <strong>选择预置地图</strong>
          <div style="margin: 8px 0;">
            <select v-model="selectedBookMapId" style="padding: 6px; min-width: 200px;">
              <option value="">空白地图（自动生成玩家）</option>
              <option v-for="m in availableBookMaps" :key="m.id" :value="m.id">{{ m.name }}</option>
            </select>
          </div>
          <button type="button" @click="confirmMapSelect" style="padding: 6px 12px; background: #2e7d32; color: white; border: none; border-radius: 4px; cursor: pointer;">确认并进入</button>
          <button type="button" @click="showMapSelect = false" style="padding: 6px 12px; margin-left: 6px;">取消</button>
        </div>
        <button
          v-if="!isGM && currentMission.show_battle"
          type="button"
          @click="enterBattle"
          style="margin-left: 8px; padding: 6px 12px; cursor: pointer;"
        >进入战斗地图</button>
      </div>

      <div v-else style="margin-top: 12px;">
        <div style="color: #666; margin-bottom: 10px;">当前没有进行中的事件</div>
        <div v-if="isGM">
          <button
            type="button"
            @click="loadBookList(); showMissionPanel = !showMissionPanel"
            style="padding: 8px 14px; background: #3949ab; color: white; border: none; border-radius: 4px; cursor: pointer;"
          >
            从记录簿选择
          </button>
          <div v-if="showMissionPanel" style="margin-top: 12px;">
            <div v-if="!bookList.length" style="color: #888; font-size: 14px;">
              记录簿为空，请先到首页「神秘事件记录簿」创建并保存
            </div>
            <div
              v-for="b in bookList"
              :key="b.id"
              style="display: flex; justify-content: space-between; align-items: center; margin: 8px 0; padding: 10px; background: #fff; border-radius: 6px;"
            >
              <span>{{ b.title }}</span>
              <button
                type="button"
                @click="startMissionFromBook(b.id)"
                style="padding: 6px 12px; background: #2e7d32; color: white; border: none; border-radius: 4px; cursor: pointer;"
              >
                开始本局
              </button>
            </div>
          </div>
        </div>
        <div v-else style="font-size: 14px; color: #888;">等待 GM 从记录簿开启事件</div>
      </div>
    </div>

    <div style="margin-bottom: 24px; border: 1px solid #ddd; border-radius: 10px; overflow: hidden;">
      <div
        v-if="displayMissionNode"
        :style="{
          minHeight: '200px',
          backgroundImage: displayMissionNode.image_url ? 'url(' + displayMissionNode.image_url + ')' : 'none',
          backgroundSize: 'cover',
          backgroundPosition: 'center',
          padding: '20px',
          color: '#fff',
          textShadow: '0 1px 3px #000',
          backgroundColor: '#333'
        }"
      >
        <div style="font-size: 20px; font-weight: bold;">{{ displayMissionNode.name }}</div>
        <div style="margin-top: 10px; white-space: pre-wrap;">{{ displayMissionNode.description }}</div>
        <div v-if="displayMissionNode.node_type === 'shop' && displayMissionNode.shop_items && displayMissionNode.shop_items.length" style="margin-top: 16px; background: rgba(0,0,0,0.6); padding: 12px; border-radius: 8px;">
          <strong>商店</strong>
          <div v-for="si in displayMissionNode.shop_items" :key="si.item_id" style="margin: 8px 0; padding: 8px; background: rgba(255,255,255,0.15); border-radius: 4px;">
            <div><strong>{{ getItemById(si.item_id)?.name || '未知物品' }}</strong> · {{ si.price }} 金币</div>
            <div style="font-size: 13px; margin-top: 4px;">{{ getItemById(si.item_id)?.description || '' }}</div>
          </div>
        </div>
      </div>
      <div
        v-else
        style="min-height: 160px; display: flex; align-items: center; justify-content: center; color: #888; background: #f5f5f5; padding: 16px; text-align: center;"
      >
        <span v-if="!currentMission">当前没有进行中的事件</span>
        <span v-else-if="!missionNodes.length">本局没有地图节点数据</span>
        <span v-else>当前节点无法显示</span>
      </div>
      <div style="padding: 10px 12px; background: #fafafa; border-top: 1px solid #eee;">
        <button type="button" @click="loadCurrentMission" style="padding: 6px 12px; margin-right: 8px; cursor: pointer;">刷新地图 / 事件</button>
        <button type="button" @click="debugMap" style="padding: 6px 12px; cursor: pointer;">调试地图</button>
      </div>
      <div
        v-if="isGM && currentMission && missionNodes.length"
        style="padding: 12px; background: #fafafa; border-top: 1px solid #eee;"
      >
        <strong style="font-size: 13px;">本局地图节点（GM）</strong>
        <div style="font-size: 12px; color: #666; margin: 6px 0 10px;">
          树形显示；点名称切换地点；公开/隐藏只影响本局
        </div>
        <div
          v-for="row in missionNodeFlat"
          :key="row.node.id"
          :style="{
            display: 'flex',
            flexWrap: 'wrap',
            alignItems: 'center',
            gap: '8px',
            marginBottom: '8px',
            paddingLeft: (8 + row.depth * 20) + 'px',
            paddingTop: '8px',
            paddingBottom: '8px',
            paddingRight: '8px',
            background: currentMissionNode && currentMissionNode.id === row.node.id ? '#e8eaf6' : '#fff',
            borderRadius: '6px'
          }"
        >
          <button
            type="button"
            @click="setCurrentNode(row.node.id)"
            style="padding: 4px 10px; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #fff;"
          >
            {{ missionNodePathLabel(row.node) }}
          </button>
          <span style="font-size: 12px; color: #888;">
            {{ row.node.visible_to_players ? '玩家可见' : '仅 GM' }}
          </span>
          <button
            type="button"
            @click="toggleMissionNodeVisibility(row.node)"
            style="padding: 4px 10px; font-size: 12px; cursor: pointer;"
          >
            {{ row.node.visible_to_players ? '设为隐藏' : '设为公开' }}
          </button>
        </div>
      </div>
    </div>

    <div style="margin: 16px 0; padding: 12px; border: 1px solid #ccc; border-radius: 8px; background: #fafafa;">
      <strong>骰子</strong>
      <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px;">
        <button type="button" @click="rollDice('1d6')">1d6</button>
        <button type="button" @click="rollDice('1d10')">1d10</button>
        <button type="button" @click="rollDice('1d12')">1d12</button>
        <button type="button" @click="rollDice('1d20')">1d20</button>
        <input v-model="customDice" placeholder="2d6+1" style="width: 80px; padding: 4px;" />
        <button type="button" @click="rollDice(customDice)">自定义</button>
      </div>
      <div style="margin-top: 8px; font-size: 13px; max-height: 120px; overflow: auto;">
        <div v-for="d in diceLogs" :key="d.id" style="padding: 2px 0;">
          {{ d.roller_name }} 掷 {{ d.formula }} → <strong>{{ d.result }}</strong>
          <span style="color:#888;">（{{ d.detail }}）</span>
        </div>
      </div>
    </div>
    
    <h2>成员名单</h2>
    <div v-if="characters.length === 0" style="color: #888;">暂无角色</div>
    <div
        v-for="char in characters.filter(x => x.name !== '__room_board')"
        :key="char.id"
        style="display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-bottom: 1px solid #eee;"
      >
        <div>
          <strong>{{ char.name }}</strong>
          <span style="color:#888; margin-left: 8px;">{{ char.player_name }}</span>
          <span v-if="char.is_locked" style="margin-left: 8px; font-size: 12px; color: #e65100;">使用中</span>
        </div>
        <div style="display: flex; gap: 8px;">
          <button
            v-if="isGM"
            type="button"
            @click="viewCharacterAsGM(char)"
            style="padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;"
          >查看</button>
          <button
            v-if="char.name === myCharacterName"
            type="button"
            @click="enterCharacter(char); page = 'character'"
            style="padding: 6px 12px; background: #2196F3; color: white; border: none; border-radius: 4px; cursor: pointer;"
          >进入角色</button>
        </div>
      </div>
  </div>
  
  <div v-else-if="page === 'battle'" style="max-width: 1100px; margin: 16px auto; font-family: sans-serif; padding: 0 12px;">
    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
      <h1 style="margin: 0;">战斗地图</h1>
      <div>
        <button type="button" @click="exitBattle" style="padding: 8px 14px;">返回大厅</button>
      </div>
    </div>
    <p style="color:#666; font-size:13px;">
      视野 {{ VIEW }}×{{ VIEW }} ／ 全图 {{ MAP_W }}×{{ MAP_H }}（六边形）
      ｜ 先点 token 再点「移动」，然后点空格
      ｜ 六角：红HP / 紫ATK / 黄SHD / 灰DEF / 蓝RES / 绿EVA
    </p>

    <div v-if="(selectedToken && getTokenSource(selectedToken)?.profession && professions[getTokenSource(selectedToken).profession]) || (currentCharacter && professions[currentCharacter.profession])" style="margin: 10px 0; padding: 10px; background: #e8f5e9; border-radius: 6px; font-size: 13px;">
      <strong style="color: #2e7d32;">AP 规则</strong>
      <template v-if="selectedToken && getTokenSource(selectedToken)?.profession">
        <div style="margin-top: 4px;">当前选中：{{ getTokenSource(selectedToken).name }}（{{ getTokenSource(selectedToken).profession }}）</div>
        <div style="margin-top: 4px; display: flex; gap: 16px; flex-wrap: wrap;">
          <span>最大 AP：<strong>{{ professions[getTokenSource(selectedToken).profession].ap }}</strong></span>
          <span>移动：{{ professions[getTokenSource(selectedToken).profession].move }}</span>
          <span>攻击：{{ professions[getTokenSource(selectedToken).profession].attack }}</span>
        </div>
      </template>
      <template v-else-if="currentCharacter && professions[currentCharacter.profession]">
        <div style="margin-top: 4px;">本职业（{{ currentCharacter.profession }}）</div>
        <div style="margin-top: 4px; display: flex; gap: 16px; flex-wrap: wrap;">
          <span>最大 AP：<strong>{{ professions[currentCharacter.profession].ap }}</strong></span>
          <span>移动：{{ professions[currentCharacter.profession].move }}</span>
          <span>攻击：{{ professions[currentCharacter.profession].attack }}</span>
        </div>
      </template>
    </div>

    <div v-if="isGM" style="margin: 10px 0; padding: 10px; background: #e3f2fd; border-radius: 6px; display: flex; flex-wrap: wrap; gap: 8px; align-items: center;">
      <strong style="font-size: 13px; color: #1565c0;">切换战斗地图：</strong>
      <select v-model="selectedMapId" @change="loadBattleMapById(selectedMapId)" style="padding: 6px;">
        <option value="">选择地图</option>
        <option v-for="m in availableBattleMaps" :key="m.id" :value="m.id">{{ m.label || m.name || '未命名地图' }}</option>
      </select>
      <button type="button" @click="loadAvailableBattleMaps" style="padding: 6px 10px;">刷新列表</button>
    </div>

    <div style="margin-bottom: 8px;">
      <button type="button" @click="viewY = viewY - 4; clampView()">上</button>
      <button type="button" @click="viewY = viewY + 4; clampView()">下</button>
      <button type="button" @click="viewX = viewX - 4; clampView()">左</button>
      <button type="button" @click="viewX = viewX + 4; clampView()">右</button>
      <span style="margin-left: 8px; font-size: 13px; color:#666;">原点 ({{ viewX }}, {{ viewY }})</span>
    </div>

    <div v-if="isGM" style="margin: 10px 0; padding: 10px; background: #fff8e1; border-radius: 6px; display: flex; flex-wrap: wrap; gap: 8px; align-items: center;">
      <strong style="font-size: 13px; color: #e65100;">编辑器：</strong>
      <button type="button" @click="editorMode = editorMode === 'obstacle' ? '' : 'obstacle'"
              :style="{ background: editorMode === 'obstacle' ? '#ff9800' : '#fff', border: '1px solid #ff9800', padding: '6px 10px', fontWeight: editorMode === 'obstacle' ? 'bold' : 'normal' }">障碍</button>
      <button type="button" @click="editorMode = editorMode === 'summon' ? '' : 'summon'"
              :style="{ background: editorMode === 'summon' ? '#7b1fa2' : '#fff', color: editorMode === 'summon' ? 'white' : '#7b1fa2', border: '1px solid #7b1fa2', padding: '6px 10px', fontWeight: editorMode === 'summon' ? 'bold' : 'normal' }">召唤物</button>
      <button type="button" @click="editorMode = editorMode === 'playerSpawn' ? '' : 'playerSpawn'"
              :style="{ background: editorMode === 'playerSpawn' ? '#4CAF50' : '#fff', color: editorMode === 'playerSpawn' ? 'white' : '#4CAF50', border: '1px solid #4CAF50', padding: '6px 10px', fontWeight: editorMode === 'playerSpawn' ? 'bold' : 'normal' }">玩家出生点</button>
      <button type="button" @click="editorMode = editorMode === 'enemySpawn' ? '' : 'enemySpawn'"
              :style="{ background: editorMode === 'enemySpawn' ? '#f44336' : '#fff', color: editorMode === 'enemySpawn' ? 'white' : '#f44336', border: '1px solid #f44336', padding: '6px 10px', fontWeight: editorMode === 'enemySpawn' ? 'bold' : 'normal' }">敌人出生点</button>
      <span v-if="editorMode" style="font-size: 12px; color: #e65100; font-weight: bold;">点击格子放置 {{ editorMode }}</span>
      <label>添加玩家</label>
      <select v-model="addPlayerId">
        <option value="">选择角色</option>
        <option v-for="c in characters" :key="c.id" :value="c.id">
          {{ c.name }}
        </option>
      </select>
      <button type="button" @click="addPlayerToMap">放到地图</button>
      <label>添加敌人</label>
      <select v-model="addEnemyId">
        <option value="">选择本局空想种</option>
        <option v-for="e in missionPhantasms" :key="e.id" :value="e.id">
          [{{ e.category }}] {{ e.name }}
        </option>
      </select>
      <button type="button" @click="addEnemyToMap">放到地图</button>
    </div>

    <div style="display: flex; gap: 16px; align-items: flex-start;">
      <!-- 职业行动侧边栏 -->
      <div v-if="currentCharacter?.profession && professions[currentCharacter.profession]" style="width: 220px; flex-shrink: 0; padding: 12px; background: #f5f5f5; border-radius: 8px; font-size: 13px; position: sticky; top: 10px;">
        <strong style="color: #5c6bc0;">{{ currentCharacter.profession }}</strong>
        <div style="margin-top: 8px;">
          <div>AP：<strong>{{ professions[currentCharacter.profession].ap }}</strong></div>
          <div style="margin-top: 4px;">移动：{{ professions[currentCharacter.profession].move }}</div>
          <div>攻击：{{ professions[currentCharacter.profession].attack }}</div>
        </div>
      </div>
      <div>
        <div
          v-for="row in VIEW"
          :key="'r'+row"
          :style="{ display: 'flex', marginLeft: (viewY + row - 1) % 2 ? '34px' : '0', marginTop: row > 1 ? '-18px' : '0' }"
        >
          <div
            v-for="col in VIEW"
            :key="'c'+col"
            @click="onCellClick(viewX + col - 1, viewY + row - 1)"
            :style="{
              width: '64px',
              height: '72px',
              clipPath: 'polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%)',
              margin: '0 2px',
              position: 'relative',
              background: tokenAt(viewX + col - 1, viewY + row - 1)
                ? (tokenAt(viewX + col - 1, viewY + row - 1).kind === 'player' ? '#bbdefb'
                   : tokenAt(viewX + col - 1, viewY + row - 1).kind === 'enemy' ? '#ffcdd2'
                   : tokenAt(viewX + col - 1, viewY + row - 1).kind === 'obstacle' ? '#212121'
                   : tokenAt(viewX + col - 1, viewY + row - 1).kind === 'summon' ? '#7b1fa2'
                   : '#fff59d')
                : ((viewX + col - 1 + viewY + row - 1) % 2 ? '#e8e8e8' : '#d0d0d0'),
              outline: selectedTokenId && tokenAt(viewX + col - 1, viewY + row - 1)?.id === selectedTokenId ? '2px solid #1565c0' : 'none',
              cursor: 'pointer',
              display: 'flex',
              alignItems: 'center',
              justifyContent: 'center'
            }"
          >
            <template v-if="tokenAt(viewX + col - 1, viewY + row - 1)">
              <template v-if="['player','enemy'].includes(tokenAt(viewX + col - 1, viewY + row - 1).kind)">
                <!-- 六角数值圆（仅玩家/敌人） -->
                <div style="position: absolute; top: 4px; left: 50%; transform: translateX(-50%); width: 14px; height: 14px; border-radius: 50%; background: #e53935; color: white; font-size: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold;" title="HP">
                  {{ tokenStatValue(tokenAt(viewX + col - 1, viewY + row - 1), 'hp') }}
                </div>
                <div style="position: absolute; top: 18px; right: 6px; width: 14px; height: 14px; border-radius: 50%; background: #9c27b0; color: white; font-size: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold;" title="ATK">
                  {{ tokenStatValue(tokenAt(viewX + col - 1, viewY + row - 1), 'atk') }}
                </div>
                <div style="position: absolute; bottom: 18px; right: 6px; width: 14px; height: 14px; border-radius: 50%; background: #fbc02d; color: #333; font-size: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold;" title="SHD">
                  {{ tokenStatValue(tokenAt(viewX + col - 1, viewY + row - 1), 'shd') }}
                </div>
                <div style="position: absolute; bottom: 4px; left: 50%; transform: translateX(-50%); width: 14px; height: 14px; border-radius: 50%; background: #757575; color: white; font-size: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold;" title="DEF">
                  {{ tokenStatValue(tokenAt(viewX + col - 1, viewY + row - 1), 'def') }}
                </div>
                <div style="position: absolute; bottom: 18px; left: 6px; width: 14px; height: 14px; border-radius: 50%; background: #1976d2; color: white; font-size: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold;" title="RES">
                  {{ tokenStatValue(tokenAt(viewX + col - 1, viewY + row - 1), 'res') }}
                </div>
                <div style="position: absolute; top: 18px; left: 6px; width: 14px; height: 14px; border-radius: 50%; background: #43a047; color: white; font-size: 8px; display: flex; align-items: center; justify-content: center; font-weight: bold;" title="EVA">
                  {{ tokenStatValue(tokenAt(viewX + col - 1, viewY + row - 1), 'eva') }}
                </div>
              </template>
              <div :style="{
                fontSize: '10px',
                fontWeight: 'bold',
                textAlign: 'center',
                zIndex: 1,
                color: ['obstacle','summon'].includes(tokenAt(viewX + col - 1, viewY + row - 1).kind) ? 'white' : '#333',
                padding: '0 4px'
              }">
                <span v-if="tokenAt(viewX + col - 1, viewY + row - 1).kind === 'obstacle'" style="font-size:8px; background:#ff9800; color:white; padding:1px 3px; border-radius:2px; margin-right:2px;">障</span>
                <span v-else-if="tokenAt(viewX + col - 1, viewY + row - 1).kind === 'summon'" style="font-size:8px; background:#7b1fa2; color:white; padding:1px 3px; border-radius:2px; margin-right:2px;">召</span>
                {{ tokenAt(viewX + col - 1, viewY + row - 1).label }}
              </div>
            </template>
          </div>
        </div>
      </div>

      <div style="width: 260px; padding: 12px; border: 1px solid #ddd; border-radius: 8px;">
        <div v-if="!selectedToken" style="color:#888;">点击格子上的 token</div>
        <div v-else>
          <div style="font-size: 18px; font-weight: bold;">{{ selectedToken.label }}</div>
          <div style="margin: 6px 0;">{{ tokenDisplayName(selectedToken) }}</div>
          <div style="font-size: 13px; color:#555;">
            ATK {{ getTokenSource(selectedToken)?.atk ?? '—' }}
            ｜ DEF {{ getTokenSource(selectedToken)?.def ?? '—' }}
            ｜ SHD {{ getTokenSource(selectedToken)?.shd ?? '—' }}
            ｜ RES {{ getTokenSource(selectedToken)?.res ?? '—' }}
            ｜ EVA {{ getTokenSource(selectedToken)?.eva ?? '—' }}
          </div>
          <div v-if="canEditHp(selectedToken)" style="margin-top: 10px; display: grid; grid-template-columns: 1fr 1fr; gap: 6px; font-size: 12px;">
            <label>HP <input type="number" :value="getTokenSource(selectedToken)?.hp_current ?? getTokenSource(selectedToken)?.hp ?? 0" @change="updateTokenStat(selectedToken, 'hp_current', $event.target.value)" style="width: 60px;" /></label>
            <label>ATK <input type="number" :value="getTokenSource(selectedToken)?.atk ?? 0" @change="updateTokenStat(selectedToken, 'atk', $event.target.value)" style="width: 60px;" /></label>
            <label>DEF <input type="number" :value="getTokenSource(selectedToken)?.def ?? 0" @change="updateTokenStat(selectedToken, 'def', $event.target.value)" style="width: 60px;" /></label>
            <label>RES <input type="number" :value="getTokenSource(selectedToken)?.res ?? 0" @change="updateTokenStat(selectedToken, 'res', $event.target.value)" style="width: 60px;" /></label>
            <label>SPD <input type="number" :value="getTokenSource(selectedToken)?.spd ?? 0" @change="updateTokenStat(selectedToken, 'spd', $event.target.value)" style="width: 60px;" /></label>
            <label>SHD <input type="number" :value="getTokenSource(selectedToken)?.shd ?? 0" @change="updateTokenStat(selectedToken, 'shd', $event.target.value)" style="width: 60px;" /></label>
            <label>EVA <input type="number" :value="getTokenSource(selectedToken)?.eva ?? 0" @change="updateTokenStat(selectedToken, 'eva', $event.target.value)" style="width: 60px;" /></label>
          </div>
          <button
            v-if="canMoveToken(selectedToken)"
            type="button"
            @click="beginMove(selectedToken)"
            style="margin-top: 10px; padding: 6px 12px;"
          >
            {{ pendingMoveTokenId === selectedToken.id ? '点空格完成移动' : '移动' }}
          </button>
          <button
            v-if="isGM && ['obstacle','summon'].includes(selectedToken.kind)"
            type="button"
            @click="renameToken(selectedToken)"
            style="margin-top: 8px; padding: 4px 10px;"
          >改名</button>
          <button
            v-if="isGM"
            type="button"
            @click="removeToken(selectedToken)"
            style="margin-top: 8px; color: #c62828;"
          >从地图移除</button>

          <!-- 技能/装备面板 -->
          <div v-if="['player','enemy'].includes(selectedToken.kind)" style="margin-top: 16px; border-top: 1px solid #eee; padding-top: 12px;">
            <div style="display: flex; gap: 6px; margin-bottom: 8px;">
              <button type="button" @click="skillPanelPage = 0" :style="{ padding: '4px 8px', background: skillPanelPage === 0 ? '#5c6bc0' : '#eee', color: skillPanelPage === 0 ? 'white' : 'black', border: 'none', borderRadius: '4px', cursor: 'pointer', fontSize: '12px' }">主动</button>
              <button type="button" @click="skillPanelPage = 1" :style="{ padding: '4px 8px', background: skillPanelPage === 1 ? '#5c6bc0' : '#eee', color: skillPanelPage === 1 ? 'white' : 'black', border: 'none', borderRadius: '4px', cursor: 'pointer', fontSize: '12px' }">被动</button>
              <button type="button" @click="skillPanelPage = 2" :style="{ padding: '4px 8px', background: skillPanelPage === 2 ? '#5c6bc0' : '#eee', color: skillPanelPage === 2 ? 'white' : 'black', border: 'none', borderRadius: '4px', cursor: 'pointer', fontSize: '12px' }">装备</button>
            </div>
            <div v-if="selectedToken.kind === 'enemy' && !isGM && !selectedToken.skills_visible" style="color:#999; font-size:13px;">
              GM 未公开此单位技能
            </div>
            <template v-else>
              <div v-if="skillPanelPage === 0">
                <div v-for="(s, i) in (getTokenSource(selectedToken)?.activeSkills || getTokenSource(selectedToken)?.active_skills || getTokenSource(selectedToken)?.skills || [])" :key="i" style="margin: 4px 0; padding: 6px; background: #fff3e0; border-radius: 4px; font-size: 12px;">
                  <strong>{{ s?.name || '空' }}</strong>
                  <span v-if="s?.cost" style="color:#888;">（{{ s.cost }} AP）</span>
                  <div v-if="s?.desc" style="color:#666; margin-top:2px;">{{ s.desc }}</div>
                </div>
                <div v-if="!(getTokenSource(selectedToken)?.activeSkills?.length || getTokenSource(selectedToken)?.active_skills?.length || getTokenSource(selectedToken)?.skills?.length)" style="color:#999; font-size:12px;">无主动技能</div>
              </div>
              <div v-else-if="skillPanelPage === 1">
                <template v-if="selectedToken.kind === 'player'">
                  <div v-for="tier in ['I','II','III']" :key="tier" style="margin-bottom: 6px;">
                    <div style="font-size:11px; color:#666;">被动 {{ tier }}</div>
                    <div v-if="getTokenSource(selectedToken)?.abilitySkills?.[tier]?.name" style="font-size:12px; padding: 2px 0;">
                      <strong>{{ getTokenSource(selectedToken).abilitySkills[tier].name }}</strong>
                      <div style="color:#666;">{{ getTokenSource(selectedToken).abilitySkills[tier].desc }}</div>
                    </div>
                    <div v-else style="font-size:12px; color:#999;">未选择</div>
                  </div>
                </template>
                <template v-else>
                  <div v-for="(s, i) in (getTokenSource(selectedToken)?.passive_skills || [])" :key="i" style="font-size:12px; padding: 2px 0;">
                    <strong>{{ s.name }}</strong>
                    <div style="color:#666;">{{ s.desc }}</div>
                  </div>
                  <div v-if="!(getTokenSource(selectedToken)?.passive_skills?.length)" style="color:#999; font-size:12px;">无被动技能</div>
                </template>
              </div>
              <div v-else>
                <div style="font-size:12px; color:#666;">装备信息待补充</div>
              </div>
            </template>
            <div v-if="isGM && selectedToken.kind === 'enemy'" style="margin-top: 8px;">
              <label style="font-size:12px;">
                <input type="checkbox" :checked="selectedToken.skills_visible" @change="toggleSkillVisible(selectedToken)" />
                对玩家可见
              </label>
            </div>
          </div>
        </div>
      </div>
    </div>

        <div style="margin: 16px 0; padding: 12px; border: 1px solid #ccc; border-radius: 8px; background: #fafafa;">
      <strong>骰子</strong>
      <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px;">
        <button type="button" @click="rollDice('1d6')">1d6</button>
        <button type="button" @click="rollDice('1d10')">1d10</button>
        <button type="button" @click="rollDice('1d12')">1d12</button>
        <button type="button" @click="rollDice('1d20')">1d20</button>
        <input v-model="customDice" placeholder="2d6+1" style="width: 80px; padding: 4px;" />
        <button type="button" @click="rollDice(customDice)">自定义</button>
      </div>
      <div style="margin-top: 8px; font-size: 13px; max-height: 120px; overflow: auto;">
        <div v-for="d in diceLogs" :key="d.id" style="padding: 2px 0;">
          {{ d.roller_name }} 掷 {{ d.formula }} → <strong>{{ d.result }}</strong>
          <span style="color:#888;">（{{ d.detail }}）</span>
        </div>
      </div>
    </div>
  </div>

  <!-- 角色详情页 -->
<div v-else-if="page === 'character'" style="max-width: 950px; margin: 30px auto; font-family: sans-serif; padding: 0 20px;">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
    <h1>扮演角色</h1>
    <div>
      <button @click="openHandbook('character')" style="padding: 8px 14px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer; margin-right: 10px;">
        查看员工手册
      </button>
      <span style="margin-right: 10px; color: #666; font-size: 13px;">
        {{ saving ? '同步中…' : '已自动保存' }}
      </span>
      <button @click="backToLobby">返回大厅</button>
      <button v-if="isGM" @click="page = 'room'">房间管理（发物品/解锁）</button>
    </div>
  </div>
  <div style="border: 1px solid #ffb74d; border-radius: 8px; margin-bottom: 12px; background: #fff8e1;">
    <div @click="noticeExpanded = !noticeExpanded; noticeDraft = roomNotice" style="padding: 12px 14px; cursor: pointer; display: flex; justify-content: space-between;">
      <strong>GM 公告栏</strong>
      <span style="color: #888;">{{ noticeExpanded ? '收起' : '展开' }}</span>
    </div>
    <div v-if="noticeExpanded" style="padding: 0 14px 14px;">
      <div style="white-space: pre-wrap; background: white; border-radius: 6px; padding: 10px; min-height: 40px;">{{ roomNotice || '暂无公告' }}</div>
      <template v-if="isGM">
        <textarea v-model="noticeDraft" rows="3" style="width: 100%; margin-top: 8px; padding: 8px; box-sizing: border-box;" placeholder="GM 公告"></textarea>
        <button type="button" @click="saveNotice" style="margin-top: 6px; padding: 6px 12px; background: #ef6c00; color: white; border: none; border-radius: 4px; cursor: pointer;">发布公告</button>
      </template>
    </div>
  </div>
  <div style="border: 1px solid #90caf9; border-radius: 8px; margin-bottom: 16px; background: #e3f2fd;">
    <div @click="chatExpanded = !chatExpanded" style="padding: 12px 14px; cursor: pointer; display: flex; justify-content: space-between;">
      <strong>玩家交流栏</strong>
      <span style="color: #888;">{{ chatExpanded ? '收起' : '展开' }}</span>
    </div>
    <div v-if="chatExpanded" style="padding: 0 14px 14px;">
      <div style="max-height: 220px; overflow: auto; background: white; border-radius: 6px; padding: 10px;">
        <div v-if="!roomChat.length" style="color: #888;">还没有消息</div>
        <div v-for="(m, i) in roomChat" :key="i" style="margin-bottom: 8px;">
          <strong>{{ m.name }}</strong>
          <span style="color: #999; font-size: 12px; margin-left: 6px;">{{ m.at }}</span>
          <div>{{ m.text }}</div>
        </div>
      </div>
      <div style="display: flex; gap: 8px; margin-top: 8px;">
        <input v-model="chatDraft" placeholder="说点什么" style="flex: 1; padding: 8px;" @keyup.enter="sendChat" />
        <button type="button" @click="sendChat" style="padding: 8px 12px; background: #1976d2; color: white; border: none; border-radius: 4px; cursor: pointer;">发送</button>
      </div>
    </div>
  </div>
  <div style="display: flex; gap: 6px; flex-wrap: wrap; margin: 8px 0 16px;">
    <button type="button" @click="characterTab = 1" :style="characterTab === 1 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">资料</button>
    <button type="button" @click="characterTab = 2" :style="characterTab === 2 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">装备 / 背包</button>
    <button type="button" @click="characterTab = 3" :style="characterTab === 3 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">属性</button>
    <button type="button" @click="characterTab = 4" :style="characterTab === 4 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">技能</button>
    <button type="button" @click="characterTab = 5" :style="characterTab === 5 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">检定</button>
    <button type="button" @click="characterTab = 6" :style="characterTab === 6 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">职业</button>
    <button type="button" @click="characterTab = 7" :style="characterTab === 7 ? 'padding: 6px 12px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;' : 'padding: 6px 12px; background: #eee; border: none; border-radius: 4px; cursor: pointer;'">语言</button>
    <span style="margin-left: auto; display: flex; gap: 6px;">
      <button type="button" @click="characterTab = Math.max(1, characterTab - 1)" style="padding: 6px 12px; cursor: pointer;">上一页</button>
      <span style="padding: 6px 4px; color: #666;">{{ characterTab }} / 7</span>
      <button type="button" @click="characterTab = Math.min(7, characterTab + 1)" style="padding: 6px 12px; cursor: pointer;">下一页</button>
    </span>
  </div>
<div v-show="characterTab === 3">
    <h2>核心属性</h2>
    <div style="margin-bottom: 12px;">
      <button type="button" @click="randomizeAttributes" style="padding: 8px 16px; background: #7e57c2; color: white; border: none; border-radius: 4px; cursor: pointer;">
        随机属性
      </button>
    </div>
<div style="margin: 12px 0 20px; display: flex; flex-direction: column; gap: 10px;">
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px;">
    <div style="border: 2px solid #e53935; border-radius: 8px; padding: 8px 10px; background: #fff5f5;">
      <label style="color: #c62828; font-weight: 600;">力量</label>
      <input type="number" step="0.1" v-model.number="currentCharacter.strength" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 2px solid #1e88e5; border-radius: 8px; padding: 8px 10px; background: #f3f8ff;">
      <label style="color: #1565c0; font-weight: 600;">智力</label>
      <input type="number" step="0.1" v-model.number="currentCharacter.intelligence" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 2px solid #43a047; border-radius: 8px; padding: 8px 10px; background: #f3fbf4;">
      <label style="color: #2e7d32; font-weight: 600;">敏捷</label>
      <input type="number" step="0.1" v-model.number="currentCharacter.agility" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
  </div>

  <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px;">
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>当前 HP</label>
      <input type="number" :value="Math.floor(currentCharacter.hp_current || 0)" @input="currentCharacter.hp_current = Number($event.target.value)" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>最大 HP</label>
      <input type="number" :value="Math.floor(currentCharacter.hp_max || 0)" @input="currentCharacter.hp_max = Number($event.target.value)" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>PP</label>
      <input type="number" v-model.number="currentCharacter.pp" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>主属性加值</label>
      <input type="number" :value="mainAttrBonus" disabled style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; background: #f0f0f0;" />
    </div>
  </div>
  <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px;">
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>ATK</label>
      <input type="number" :value="Math.floor(currentCharacter.atk || 0)" @input="currentCharacter.atk = Number($event.target.value)" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>DEF</label>
      <input type="number" :value="Math.floor(currentCharacter.def || 0)" @input="currentCharacter.def = Number($event.target.value)" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>RES</label>
      <input type="number" :value="Math.floor(currentCharacter.res || 0)" @input="currentCharacter.res = Number($event.target.value)" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>SPD</label>
      <input type="number" :value="Math.floor(currentCharacter.spd || 0)" @input="currentCharacter.spd = Number($event.target.value)" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>EVA</label>
      <input type="number" v-model.number="currentCharacter.eva" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
  </div>
  <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px;">
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>移动格</label>
      <input type="number" v-model.number="currentCharacter.move_range" style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box;" />
    </div>
    <div style="border: 1px solid #ddd; border-radius: 8px; padding: 8px 10px;">
      <label>攻击距离</label>
      <input type="number" :value="attackRange" disabled style="width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; background: #f0f0f0;" />
    </div>
  </div>
</div>

</div>

<div v-show="characterTab === 1">

    <!-- 基础信息 / 个人资料 -->
    <h3 style="margin: 16px 0 8px;">个人资料</h3>
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 25px;">
      <div>
        <label>角色姓名</label><br />
        <input v-model="currentCharacter.name" style="width: 100%; padding: 8px;" />
      </div>
      <div>
        <label>玩家昵称</label><br />
        <input v-model="currentCharacter.player_name" style="width: 100%; padding: 8px;" />
      </div>
      <div>
        <label>性别</label><br />
        <select v-model="currentCharacter.gender" style="width: 100%; padding: 8px;">
          <option value="">未填写</option>
          <option>男</option>
          <option>女</option>
          <option>其他</option>
        </select>
      </div>
      <div>
        <label>年龄</label><br />
        <input type="number" v-model.number="currentCharacter.age" style="width: 100%; padding: 8px;" />
      </div>
      <div>
        <label>出身</label><br />
        <template v-if="currentCharacter.origin_locked">
          <div style="padding: 8px; background: #f5f5f5; border-radius: 4px;">{{ currentCharacter.origin }}</div>
          <div style="font-size: 13px; color: #555; margin-top: 6px; white-space: pre-line;">{{ origins[currentCharacter.origin]?.desc }}</div>
        </template>
        <template v-else>
          <select v-model="currentCharacter.origin" style="width: 100%; padding: 8px;">
            <option value="">未选择</option>
            <option v-for="(o, name) in origins" :key="name" :value="name">{{ name }}（{{ Object.entries(o.skills).map(([k,v]) => k + '+' + v).join('，') }}）</option>
          </select>
          <button v-if="currentCharacter.origin" @click="confirmOrigin" style="margin-top: 6px; padding: 6px 12px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer;">确认出身</button>
        </template>
      </div>
      <div>
        <label>掌握的语言</label><br />
        <input v-model="currentCharacter.languages" placeholder="例如：汉语、英语" style="width: 100%; padding: 8px;" />
      </div>
      <div style="grid-column: 1 / -1;">
        <label>阵营（点击展开定义）</label>
        <div style="display: flex; gap: 12px; margin-top: 6px; flex-wrap: wrap;">
          <div>
            <strong>A 类</strong>
            <select v-model="currentCharacter.alignment_a" style="margin-left: 6px; padding: 6px;">
              <option value="">未选</option>
              <option value="秩序">秩序</option>
              <option value="混沌">混沌</option>
              <option value="中立">中立</option>
            </select>
          </div>
          <div>
            <strong>B 类</strong>
            <select v-model="currentCharacter.alignment_b" style="margin-left: 6px; padding: 6px;">
              <option value="">未选</option>
              <option value="善">善</option>
              <option value="恶">恶</option>
              <option value="中庸">中庸</option>
            </select>
          </div>
        </div>
        <details style="margin-top: 8px; font-size: 13px; color: #555;">
          <summary style="cursor: pointer;">查看阵营定义</summary>
          <div style="padding: 8px; background: #f9f9f9; border-radius: 6px; margin-top: 4px;">
            <p><strong>秩序</strong>：按照普世规则行动，尊重法律。</p>
            <p><strong>混沌</strong>：不信任普世规则，不会在法律的界定范围内行动。</p>
            <p><strong>中立</strong>：一定程度上遵守普世规则，根本上按照自己的心意行动。</p>
            <p><strong>善</strong>：为他人着想，乐于助人。</p>
            <p><strong>恶</strong>：视他人为消耗品，不择手段。</p>
            <p><strong>中庸</strong>：自我中心，依据对自身的利益来判定对待他人的方式。</p>
          </div>
        </details>
      </div>
      <div style="grid-column: 1 / -1;">
        <label>外貌</label><br />
        <textarea v-model="currentCharacter.appearance" rows="2" style="width: 100%; padding: 8px; box-sizing: border-box;" placeholder="身高、发色、特征等"></textarea>
      </div>
      <div style="grid-column: 1 / -1;">
        <label>具体性格描述</label><br />
        <textarea v-model="currentCharacter.personality" rows="2" style="width: 100%; padding: 8px; box-sizing: border-box;" placeholder="说话方式、习惯、性格特点"></textarea>
      </div>
    </div>
</div>

<div v-show="characterTab === 5">
<!-- 检定技能栏（可折叠） -->
<div style="margin: 30px 0; border: 1px solid #ddd; border-radius: 8px; overflow: hidden;">
  <div @click="skillsExpanded = !skillsExpanded"
       style="padding: 14px 18px; background: #f5f5f5; cursor: pointer; display: flex; justify-content: space-between; align-items: center; user-select: none;">
    <strong style="font-size: 16px;">检定技能栏</strong>
    <span style="color: #666; font-size: 14px;">
      {{ skillsExpanded ? '▲ 收起' : '▼ 展开' }}
    </span>
  </div>


</div>
</div>
<div v-show="characterTab === 4">
  <h2>思维学库（{{ (currentCharacter.skillLibrary || []).length }} / 8）</h2>
  <div v-if="!currentCharacter.initial_skills_chosen && currentCharacter.profession" style="margin-bottom: 12px;">
    <button type="button" @click="startInitialSelect" style="padding: 8px 16px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;">
      选择初始技能
    </button>
  </div>
  <div v-if="initialSelecting" style="margin-bottom: 16px; padding: 12px; background: #e3f2fd; border-radius: 8px;">
    <strong>
      {{ ['Caster','Warlock','雨】'].includes(currentCharacter.profession) ? '选择初始技能' : `第 ${initialRound + 1} 轮 / 3` }}
      （已选 {{ initialSelected.length }}）
    </strong>
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 8px; margin-top: 8px;">
      <div v-for="item in initialChoices" :key="item.name"
           @click="toggleInitialSelect(item)"
           :style="{ padding: '8px', background: initialSelected.some(s => s.name === item.name) ? '#bbdefb' : '#fff', border: '1px solid #90caf9', borderRadius: '4px', cursor: 'pointer' }">
        <strong>{{ item.name }}</strong>
        <div style="font-size: 12px; color: #555; margin-top: 4px;">{{ item.desc }}</div>
      </div>
    </div>
    <button type="button"
            @click="['Caster','Warlock','雨】'].includes(currentCharacter.profession) ? confirmInitialSelect() : confirmRegularRound()"
            style="margin-top: 10px; padding: 6px 14px; background: #1976d2; color: white; border: none; border-radius: 4px; cursor: pointer;">
      {{ ['Caster','Warlock','雨】'].includes(currentCharacter.profession) ? '确认选择' : (initialRound < 2 ? '确认本轮' : '完成选择') }}
    </button>
    <button type="button" @click="initialSelecting = false" style="margin-left: 8px; padding: 6px 14px;">取消</button>
  </div>
  <p style="color:#666; font-size:13px; margin-bottom:12px;">获得技能后先进入学库，再从学库装备到下方栏位。学库最多8个。</p>
  <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 10px; margin-bottom: 20px;">
    <div v-for="(s, i) in (currentCharacter.skillLibrary || [])" :key="s.id || i"
         style="border: 1px solid #ddd; border-radius: 6px; padding: 10px; background: #fafafa;">
      <div style="display: flex; justify-content: space-between; align-items: center;">
        <strong>{{ s.name }}</strong>
        <span style="font-size:11px; color:#888;">{{ s.type }}</span>
      </div>
      <div style="font-size:12px; color:#555; margin-top:4px; white-space: pre-line;">{{ s.desc }}</div>
      <div style="margin-top:8px; display: flex; gap: 6px; flex-wrap: wrap;">
        <template v-if="currentCharacter.profession === 'Caster'">
          <button v-for="n in 4" :key="n" type="button" @click="equipFromLibrary(i, 'special' + n)" style="font-size:11px; padding:3px 8px;">魔术栏{{ n }}</button>
        </template>
        <template v-else-if="currentCharacter.profession === 'Warlock'">
          <button v-for="n in 3" :key="n" type="button" @click="equipFromLibrary(i, 'special' + n)" style="font-size:11px; padding:3px 8px;">契约栏{{ n }}</button>
        </template>
        <template v-else-if="currentCharacter.profession === '雨】'">
          <button v-for="n in 4" :key="n" type="button" @click="equipFromLibrary(i, 'special' + n)" style="font-size:11px; padding:3px 8px;">巫毒栏{{ n }}</button>
        </template>
        <template v-else>
          <button type="button" @click="equipFromLibrary(i, 'slot1')" style="font-size:11px; padding:3px 8px;">装备到栏1</button>
          <button type="button" @click="equipFromLibrary(i, 'slot2')" style="font-size:11px; padding:3px 8px;">栏2</button>
          <button type="button" @click="equipFromLibrary(i, 'slot3')" style="font-size:11px; padding:3px 8px;">栏3</button>
        </template>
        <button type="button" @click="removeFromLibrary(i)" style="font-size:11px; padding:3px 8px; color:#c62828; background:none; border:none;">移除</button>
      </div>
    </div>
  </div>

  <!-- 特殊职业栏位 -->
  <template v-if="currentCharacter.profession === 'Caster'">
    <h3>魔术栏</h3>
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 16px;">
      <div v-for="n in 4" :key="n" style="border: 1px dashed #9c27b0; border-radius: 6px; padding: 10px;">
        <div style="font-size:12px; color:#888;">魔术栏 {{ n }}</div>
        <div v-if="currentCharacter.equippedSkills?.['special' + n]">
          <strong>{{ currentCharacter.equippedSkills['special' + n].name }}</strong>
          <button type="button" @click="unequipSlot('special' + n)" style="margin-left:8px; font-size:11px; color:#c62828; background:none; border:none;">卸下</button>
        </div>
        <div v-else style="color:#bbb; font-size:13px;">空</div>
      </div>
    </div>
  </template>
  <template v-else-if="currentCharacter.profession === 'Warlock'">
    <h3>契约栏</h3>
    <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; margin-bottom: 16px;">
      <div v-for="n in 3" :key="n" style="border: 1px dashed #ff9800; border-radius: 6px; padding: 10px;">
        <div style="font-size:12px; color:#888;">契约栏 {{ n }}</div>
        <div v-if="currentCharacter.equippedSkills?.['special' + n]">
          <strong>{{ currentCharacter.equippedSkills['special' + n].name }}</strong>
          <button type="button" @click="unequipSlot('special' + n)" style="margin-left:8px; font-size:11px; color:#c62828; background:none; border:none;">卸下</button>
        </div>
        <div v-else style="color:#bbb; font-size:13px;">空</div>
      </div>
    </div>
  </template>
  <template v-else-if="currentCharacter.profession === '雨】'">
    <h3>巫毒被动栏</h3>
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 16px;">
      <div v-for="n in 4" :key="n" style="border: 1px dashed #4CAF50; border-radius: 6px; padding: 10px;">
        <div style="font-size:12px; color:#888;">巫毒栏 {{ n }}</div>
        <div v-if="currentCharacter.equippedSkills?.['special' + n]">
          <strong>{{ currentCharacter.equippedSkills['special' + n].name }}</strong>
          <button type="button" @click="unequipSlot('special' + n)" style="margin-left:8px; font-size:11px; color:#c62828; background:none; border:none;">卸下</button>
        </div>
        <div v-else style="color:#bbb; font-size:13px;">空</div>
      </div>
    </div>
  </template>
  <template v-else>
    <h3>主动技能栏</h3>
    <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; margin-bottom: 16px;">
      <div v-for="n in 3" :key="n" style="border: 1px dashed #5c6bc0; border-radius: 6px; padding: 10px;">
        <div style="font-size:12px; color:#888;">主动栏 {{ n }}</div>
        <div v-if="currentCharacter.equippedSkills?.['slot' + n]">
          <strong>{{ currentCharacter.equippedSkills['slot' + n].name }}</strong>
          <button type="button" @click="unequipSlot('slot' + n)" style="margin-left:8px; font-size:11px; color:#c62828; background:none; border:none;">卸下</button>
        </div>
        <div v-else style="color:#bbb; font-size:13px;">空</div>
      </div>
    </div>
  </template>
</div>
<div v-show="characterTab === 5">
  <div v-show="skillsExpanded" style="padding: 20px;">
    <div style="margin-bottom: 16px; padding: 10px; background: #e3f2fd; border-radius: 6px;">
      可分配点数：<strong>{{ skillPointsLeft }}</strong> / {{ skillPointsTotal }}
      <span style="color: #666; margin-left: 8px; font-size: 13px;">（创建时单技能最高 5，最终上限 13）</span>
    </div>
    <!-- 力量相关 -->
    <h3 style="margin: 0 0 12px; color: #c62828; border-bottom: 1px solid #ffcdd2; padding-bottom: 6px;">与力量属性有关的能力</h3>
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 12px; margin-bottom: 24px;">
      <div style="padding: 6px;">
        <label>运动</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('athletics')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.athletics || 1 }}</span>
          <button type="button" @click="increaseSkill('athletics')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          攀爬、游泳、跳跃、破门、摔跤等
        </div>
      </div>
      <div style="padding: 6px;">
        <label>坚韧</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('toughness')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.toughness || 1 }}</span>
          <button type="button" @click="increaseSkill('toughness')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          身体强韧程度，面对伤害的承受能力
        </div>
      </div>
      <div style="padding: 6px;">
        <label>巫毒</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('voodoo')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.voodoo || 1 }}</span>
          <button type="button" @click="increaseSkill('voodoo')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          对巫毒仪式和造物的知识
        </div>
      </div>
      <div style="padding: 6px;">
        <label>威吓</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('intimidate')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.intimidate || 1 }}</span>
          <button type="button" @click="increaseSkill('intimidate')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          威胁、逼问、震慑
        </div>
      </div>
    </div>

    <!-- 敏捷相关（绿色） -->
    <h3 style="margin: 0 0 12px; color: #2e7d32; border-bottom: 1px solid #c8e6c9; padding-bottom: 6px;">与敏捷属性有关的能力</h3>
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 12px; margin-bottom: 24px;">
      <div style="padding: 6px;">
        <label>特技</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('acrobatics')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.acrobatics || 1 }}</span>
          <button type="button" @click="increaseSkill('acrobatics')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          平衡、翻滚、穿越困难地形
        </div>
      </div>
      <div style="padding: 6px;">
        <label>巧手</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('sleight')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.sleight || 1 }}</span>
          <button type="button" @click="increaseSkill('sleight')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          开锁、偷窃、解除陷阱、掉包
        </div>
      </div>
      <div style="padding: 6px;">
        <label>隐匿</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('stealth')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.stealth || 1 }}</span>
          <button type="button" @click="increaseSkill('stealth')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          潜行、躲藏
        </div>
      </div>
      <div style="padding: 6px;">
        <label>求生</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('survival')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.survival || 1 }}</span>
          <button type="button" @click="increaseSkill('survival')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          追踪、野外生存、找路、预测天气
        </div>
      </div>
      <div style="padding: 6px;">
        <label>驯兽</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('animal')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.animal || 1 }}</span>
          <button type="button" @click="increaseSkill('animal')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          与动物互动、安抚、骑乘判断
        </div>
      </div>
    </div>

    <!-- 智力相关（蓝色） -->
    <h3 style="margin: 0 0 12px; color: #1565c0; border-bottom: 1px solid #bbdefb; padding-bottom: 6px;">与智力属性有关的能力</h3>
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 12px;">
      <div style="padding: 6px;">
        <label>洞悉</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('insight')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.insight || 1 }}</span>
          <button type="button" @click="increaseSkill('insight')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          察觉谎言、情绪、意图
        </div>
      </div>
      <div style="padding: 6px;">
        <label>医疗</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('medicine')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.medicine || 1 }}</span>
          <button type="button" @click="increaseSkill('medicine')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          诊断伤势、疾病、稳定濒死
        </div>
      </div>
      <div style="padding: 6px;">
        <label>察觉</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('perception')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.perception || 1 }}</span>
          <button type="button" @click="increaseSkill('perception')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          发现隐藏事物、听到动静、观察细节
        </div>
      </div>
      <div style="padding: 6px;">
        <label>欺瞒</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('deception')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.deception || 1 }}</span>
          <button type="button" @click="increaseSkill('deception')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          说谎、伪装、欺骗
        </div>
      </div>

      <div style="padding: 6px;">
        <label>说服</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('persuasion')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.persuasion || 1 }}</span>
          <button type="button" @click="increaseSkill('persuasion')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          谈判、劝说、外交
        </div>
      </div>

      <div style="padding: 6px;">
        <label>知识</label><br />
        <div style="display: flex; align-items: center; gap: 8px; margin-top: 4px;">
          <button type="button" @click="decreaseSkill('knowledge')" style="padding: 4px 10px; cursor: pointer;">-</button>
          <span style="min-width: 24px; text-align: center; font-weight: bold;">{{ currentCharacter.skills.knowledge || 1 }}</span>
          <button type="button" @click="increaseSkill('knowledge')" style="padding: 4px 10px; cursor: pointer;">+</button>
        </div>
        <div style="font-size: 12px; color: #888; margin-top: 2px;">
          历史、神秘学、仪式、图书馆、科技
        </div>
      </div>
    </div>
  </div>
</div>
<div v-show="characterTab === 2">
  <!-- 装备栏 -->
<h2>装备栏</h2>

<div v-if="currentClassInfo" style="margin-bottom: 12px; padding: 10px 14px; background: #e3f2fd; border-radius: 6px; font-size: 14px; color: #1565c0;">
  <strong>本职业可装备：</strong>
  {{ currentClassInfo.equipment || '暂无详细说明' }}
</div>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 24px;">
<!-- 头盔 -->
<div style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">头盔</label>
  <div @click="slotExpanded = slotExpanded === 'helmet' ? '' : 'helmet'"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.helmet)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.helmet))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.helmet))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <strong>{{ getItemById(currentCharacter.inventory.equipment.helmet).name }}</strong>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ slotExpanded === 'helmet' ? '收起' : '选择' }}</span>
  </div>
  <div v-if="slotExpanded === 'helmet'" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('helmet').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的头盔</div>
    <div v-for="cat in getOwnedCategories('helmet')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('helmet', cat)" :key="entry.item_id"
           @click="equipItem('helmet', entry.item_id); slotExpanded = ''"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img
            v-if="getItemIcon(entry.item)"
            :src="getItemIcon(entry.item)"
            style="width: 24px; height: 24px; image-rendering: pixelated;"
          />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.helmet"
            @click="unequipItem('helmet'); slotExpanded = ''"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>

<!-- 胸甲 -->
<div style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">胸甲</label>
  <div @click="slotExpanded = slotExpanded === 'chest' ? '' : 'chest'"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.chest)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.chest))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.chest))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <strong>{{ getItemById(currentCharacter.inventory.equipment.chest).name }}</strong>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ slotExpanded === 'chest' ? '收起' : '选择' }}</span>
  </div>
  <div v-if="slotExpanded === 'chest'" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('chest').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的胸甲</div>
    <div v-for="cat in getOwnedCategories('chest')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('chest', cat)" :key="entry.item_id"
           @click="equipItem('chest', entry.item_id); slotExpanded = ''"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img v-if="getItemIcon(entry.item)" :src="getItemIcon(entry.item)" style="width: 24px; height: 24px; image-rendering: pixelated;" />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.chest"
            @click="unequipItem('chest'); slotExpanded = ''"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>

<!-- 护腿 -->
<div style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">护腿</label>
  <div @click="slotExpanded = slotExpanded === 'legs' ? '' : 'legs'"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.legs)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.legs))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.legs))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <strong>{{ getItemById(currentCharacter.inventory.equipment.legs).name }}</strong>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ slotExpanded === 'legs' ? '收起' : '选择' }}</span>
  </div>
  <div v-if="slotExpanded === 'legs'" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('legs').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的护腿</div>
    <div v-for="cat in getOwnedCategories('legs')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('legs', cat)" :key="entry.item_id"
           @click="equipItem('legs', entry.item_id); slotExpanded = ''"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img v-if="getItemIcon(entry.item)" :src="getItemIcon(entry.item)" style="width: 24px; height: 24px; image-rendering: pixelated;" />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.legs"
            @click="unequipItem('legs'); slotExpanded = ''"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>

<!-- 主手栏 -->
<div style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">主手栏</label>
  <div @click="mainHandExpanded = !mainHandExpanded"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.mainHand)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.mainHand))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.mainHand))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <span>
        <strong>{{ getItemById(currentCharacter.inventory.equipment.mainHand).name }}</strong>
        <span style="color: #888; margin-left: 6px;">{{ getItemById(currentCharacter.inventory.equipment.mainHand).category }}</span>
      </span>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ mainHandExpanded ? '收起' : '选择' }}</span>
  </div>
  <div v-if="mainHandExpanded" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('mainHand').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的主手物品</div>
    <div v-for="cat in getOwnedCategories('mainHand')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('mainHand', cat)" :key="entry.item_id"
           @click="equipItem('mainHand', entry.item_id); mainHandExpanded = false"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img v-if="getItemIcon(entry.item)" :src="getItemIcon(entry.item)" style="width: 24px; height: 24px; image-rendering: pixelated;" />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.mainHand"
            @click="unequipItem('mainHand'); mainHandExpanded = false"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>

<!-- 副手栏 -->
<div style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">副手栏</label>
  <div @click="offHandExpanded = !offHandExpanded"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.offHand)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.offHand))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.offHand))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <span>
        <strong>{{ getItemById(currentCharacter.inventory.equipment.offHand).name }}</strong>
        <span style="color: #888; margin-left: 6px;">{{ getItemById(currentCharacter.inventory.equipment.offHand).category }}</span>
      </span>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ offHandExpanded ? '收起' : '选择' }}</span>
  </div>
  <div v-if="offHandExpanded" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('offHand').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的副手物品</div>
    <div v-for="cat in getOwnedCategories('offHand')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('offHand', cat)" :key="entry.item_id"
           @click="equipItem('offHand', entry.item_id); offHandExpanded = false"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img v-if="getItemIcon(entry.item)" :src="getItemIcon(entry.item)" style="width: 24px; height: 24px; image-rendering: pixelated;" />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.offHand"
            @click="unequipItem('offHand'); offHandExpanded = false"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>

<!-- 护身符 -->
<div v-if="currentClassInfo && currentClassInfo.canUseBuff" style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">护身符</label>
  <div @click="slotExpanded = slotExpanded === 'amulet' ? '' : 'amulet'"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.amulet)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.amulet))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.amulet))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <strong>{{ getItemById(currentCharacter.inventory.equipment.amulet).name }}</strong>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ slotExpanded === 'amulet' ? '收起' : '选择' }}</span>
  </div>
  <div v-if="slotExpanded === 'amulet'" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('amulet').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的护身符</div>
    <div v-for="cat in getOwnedCategories('amulet')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('amulet', cat)" :key="entry.item_id"
           @click="equipItem('amulet', entry.item_id); slotExpanded = ''"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img v-if="getItemIcon(entry.item)" :src="getItemIcon(entry.item)" style="width: 24px; height: 24px; image-rendering: pixelated;" />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.amulet"
            @click="unequipItem('amulet'); slotExpanded = ''"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>

<!-- 背包（装备位） -->
<div style="border: 1px solid #ddd; border-radius: 8px; padding: 12px;">
  <label style="font-weight: bold;">背包</label>
  <div style="font-size: 12px; color: #666; margin-top: 4px;">{{ backpackCapacity }} 格 / 超重 {{ overweightCapacity }} 格</div>
  <div @click="slotExpanded = slotExpanded === 'backpack' ? '' : 'backpack'"
       style="margin-top: 8px; padding: 10px; background: #fafafa; border: 1px dashed #ccc; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
    <span v-if="getItemById(currentCharacter.inventory.equipment.backpack)" style="display: flex; align-items: center; gap: 6px;">
      <img
        v-if="getItemIcon(getItemById(currentCharacter.inventory.equipment.backpack))"
        :src="getItemIcon(getItemById(currentCharacter.inventory.equipment.backpack))"
        style="width: 32px; height: 32px; image-rendering: pixelated;"
      />
      <strong>{{ getItemById(currentCharacter.inventory.equipment.backpack).name }}</strong>
    </span>
    <span v-else style="color: #999;">无物品</span>
    <span style="color: #888; font-size: 13px;">{{ slotExpanded === 'backpack' ? '收起' : '选择' }}</span>
  </div>
  <div v-if="slotExpanded === 'backpack'" style="margin-top: 8px; border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; background: #fff;">
    <div v-if="getOwnedCategories('backpack').length === 0" style="color: #bbb; font-size: 13px;">背包中没有可装备的背包</div>
    <div v-for="cat in getOwnedCategories('backpack')" :key="cat" style="margin-bottom: 8px;">
      <div style="font-size: 13px; color: #666; margin-bottom: 4px;">{{ cat }}</div>
      <div v-for="entry in getItemsByCategory('backpack', cat)" :key="entry.item_id"
           @click="equipItem('backpack', entry.item_id); slotExpanded = ''"
           style="padding: 6px 8px; margin-bottom: 4px; background: #f5f5f5; border-radius: 4px; cursor: pointer; display: flex; justify-content: space-between; align-items: center;">
        <span style="display: flex; align-items: center; gap: 6px;">
          <img v-if="getItemIcon(entry.item)" :src="getItemIcon(entry.item)" style="width: 24px; height: 24px; image-rendering: pixelated;" />
          {{ entry.item.name }}
        </span>
        <span style="color: #888;">×{{ entry.quantity }}</span>
      </div>
    </div>
    <button v-if="currentCharacter.inventory.equipment.backpack"
            @click="unequipItem('backpack'); slotExpanded = ''"
            style="margin-top: 6px; padding: 6px 12px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 13px;">
      卸下
    </button>
  </div>
</div>
</div>

<!-- 物品栏（背包内） -->
<h2>物品栏（背包内）</h2>

<div style="margin-bottom: 12px; padding: 10px 14px; background: #f5f5f5; border-radius: 6px; font-size: 14px; line-height: 1.6;">
  <div>
    背包格：
    <strong>{{ normalUsed }}</strong> / {{ backpackCapacity }}
    <span v-if="!currentCharacter.inventory.equipment.backpack" style="color: #888; font-size: 12px; margin-left: 6px;">
      （未装备背包，默认 5 格）
    </span>
  </div>
  <div>
    超重格：
    <strong :style="{ color: overweightUsed > 0 ? '#e65100' : '#333' }">
      {{ overweightUsed }}
    </strong>
    / {{ overweightCapacity }}
    <span v-if="overweightUsed > 0" style="color: #e65100; font-size: 12px; margin-left: 6px;">
      （超重中，SPD 将受惩罚）
    </span>
  </div>
</div>

<div style="border: 1px solid #ddd; border-radius: 8px; padding: 15px; margin: 15px 0;">
  <div v-if="!currentCharacter.inventory?.items || currentCharacter.inventory.items.length === 0" style="color: #888; margin-bottom: 15px;">
    目前没有物品（需要 GM 发放后才会出现）
  </div>

  <div v-for="(entry, index) in currentCharacter.inventory.items" :key="entry.id || index"
       style="padding: 10px 0; border-bottom: 1px solid #eee;">
    <div style="display: flex; justify-content: space-between; align-items: center; gap: 8px;">
      <div @click="expandedItemIndex = expandedItemIndex === index ? -1 : index" style="display: flex; align-items: center; gap: 8px; cursor: pointer; flex: 1;">
        <img
          v-if="getItemIcon(getItemById(entry.item_id))"
          :src="getItemIcon(getItemById(entry.item_id))"
          style="width: 32px; height: 32px; image-rendering: pixelated; flex-shrink: 0;"
        />
        <div>
          <strong>{{ getItemById(entry.item_id)?.name || '未知物品' }}</strong>
          <span style="color: #666; margin-left: 8px;">× {{ entry.quantity }}</span>
          <span v-if="getItemById(entry.item_id)" style="color: #999; margin-left: 8px; font-size: 13px;">
            （{{ getItemById(entry.item_id).category }} · {{ getItemById(entry.item_id).sub_type }}）
          </span>
          <div style="font-size: 12px; color: #aaa; margin-top: 2px;">
            占用 {{ ((getItemById(entry.item_id)?.slots) || 1) * (entry.quantity || 1) }} 格 · {{ expandedItemIndex === index ? '收起详情' : '查看详情' }}
          </div>
        </div>
      </div>
      <div style="display: flex; gap: 6px;">
        <button type="button" @click="discardItem(index, false)" style="padding: 4px 10px; background: #fff; color: #c62828; border: 1px solid #ef9a9a; border-radius: 4px; cursor: pointer; font-size: 12px;">丢弃 1</button>
        <button v-if="(entry.quantity || 1) > 1" type="button" @click="discardItem(index, true)" style="padding: 4px 10px; background: #f44336; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 12px;">全部丢弃</button>
      </div>
    </div>
    <div v-if="expandedItemIndex === index && getItemById(entry.item_id)" style="margin-top: 10px; padding: 12px; background: #fafafa; border-radius: 8px; display: flex; gap: 14px;">
      <img v-if="getItemById(entry.item_id).image_url" :src="getItemById(entry.item_id).image_url" style="width: 140px; height: 140px; object-fit: contain; background: #fff; border-radius: 6px;" />
      <div style="flex: 1; font-size: 14px; line-height: 1.6;">
        <div><strong>{{ getItemById(entry.item_id).name }}</strong></div>
        <div style="color: #666;">{{ getItemById(entry.item_id).category }} · {{ getItemById(entry.item_id).sub_type }} · 占用 {{ getItemById(entry.item_id).slots || 1 }} 格 · 攻击距离 {{ itemAttackRange(getItemById(entry.item_id)) }}</div>
        <div style="margin-top: 6px; color: #333;">
          力量 {{ getItemById(entry.item_id).strength || 0 }}　敏捷 {{ getItemById(entry.item_id).agility || 0 }}　智力 {{ getItemById(entry.item_id).intelligence || 0 }}　ATK {{ getItemById(entry.item_id).atk || 0 }}　HP {{ getItemById(entry.item_id).hp || 0 }}　DEF {{ getItemById(entry.item_id).def || 0 }}　RES {{ getItemById(entry.item_id).res || 0 }}　SPD {{ getItemById(entry.item_id).spd || 0 }}
        </div>
        <div v-if="getItemById(entry.item_id).skills && getItemById(entry.item_id).skills.length" style="margin-top: 8px;">
          <div v-for="(sk, si) in getItemById(entry.item_id).skills" :key="si">
            <strong>{{ sk.name }}</strong>：{{ sk.desc }}
          </div>
        </div>
        <div style="margin-top: 8px; white-space: pre-wrap;">{{ getItemById(entry.item_id).description }}</div>
      </div>
    </div>
  </div>
</div>

<h2>备注 / 讯息栏</h2>
<textarea v-model="currentCharacter.notes" rows="4" style="width: 100%; padding: 8px; margin-top: 8px;" placeholder="临时状态、任务笔记等..."></textarea>
</div>

<!-- 职业页 -->
<div v-show="characterTab === 6" style="margin-top: 16px;">
  <h2>职业</h2>
  <div v-if="currentCharacter.profession_locked" style="padding: 16px; background: #e8f5e9; border-radius: 8px; margin-bottom: 16px;">
    <strong>已确认职业：{{ currentCharacter.profession }}</strong>
    <div style="margin-top: 8px; font-size: 14px; white-space: pre-line;">
      <div><strong>装备要求：</strong>{{ professions[currentCharacter.profession]?.equipment }}</div>
      <div style="margin-top: 6px;"><strong>职业能力：</strong>{{ professions[currentCharacter.profession]?.ability }}</div>
      <div style="margin-top: 6px;"><strong>基础：</strong>{{ professions[currentCharacter.profession]?.atk }}ATK　{{ professions[currentCharacter.profession]?.spd }}SPD　{{ professions[currentCharacter.profession]?.ap }}AP</div>
      <div style="margin-top: 4px;"><strong>移动：</strong>{{ professions[currentCharacter.profession]?.move }}</div>
      <div><strong>攻击：</strong>{{ professions[currentCharacter.profession]?.attack }}</div>
    </div>
  </div>
  <div v-else>
    <p style="color: #666; margin-bottom: 12px;">选择职业后点击确认即可锁定，锁定后无法更改。</p>
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 12px;">
      <div v-for="(p, name) in professions" :key="name"
           @click="currentCharacter.profession = name"
           :style="currentCharacter.profession === name ? 'border: 2px solid #5c6bc0; border-radius: 8px; padding: 12px; cursor: pointer; background: #e8eaf6;' : 'border: 1px solid #ddd; border-radius: 8px; padding: 12px; cursor: pointer;'">
        <strong>{{ name }}</strong>
        <div style="font-size: 13px; color: #555; margin-top: 6px; white-space: pre-line;">{{ p.ability }}</div>
        <div style="font-size: 12px; color: #888; margin-top: 6px;">{{ p.atk }}ATK　{{ p.spd }}SPD　{{ p.ap }}AP</div>
      </div>
    </div>
    <button v-if="currentCharacter.profession" @click="confirmProfession" style="margin-top: 16px; padding: 10px 20px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer;">确认职业</button>
  </div>
</div>

<!-- 语言页 -->
<div v-show="characterTab === 7" style="margin-top: 16px;">
  <h2>语言</h2>
  <p style="color: #666; font-size: 14px;">出身会自动提供对应语言的 2 级能力。可在此手动添加其他语言（仅记录，不检查技能点）。</p>
  <div style="margin: 12px 0;">
    <div v-for="(lang, i) in (currentCharacter.languages || [])" :key="i" style="display: flex; align-items: center; gap: 10px; margin-bottom: 8px; padding: 8px; background: #fafafa; border-radius: 6px;">
      <strong>{{ lang.name }}</strong>
      <span style="color: #666;">{{ lang.level }} 级</span>
      <button type="button" @click="currentCharacter.languages.splice(i, 1)" style="margin-left: auto; padding: 4px 8px; font-size: 12px; color: #c62828; background: none; border: none; cursor: pointer;">移除</button>
    </div>
  </div>
  <div style="display: flex; gap: 8px; flex-wrap: wrap; align-items: center;">
    <select v-model="newLangName" style="padding: 8px;">
      <option value="">选择语言</option>
      <option v-for="l in languageList" :key="l" :value="l">{{ l }}</option>
    </select>
    <select v-model="newLangLevel" style="padding: 8px;">
      <option :value="1">1 级</option>
      <option :value="2">2 级</option>
    </select>
    <button type="button" @click="addLanguage" style="padding: 8px 14px; background: #5c6bc0; color: white; border: none; border-radius: 4px; cursor: pointer;">添加</button>
  </div>
</div>
</div>

<div v-else-if="page === 'magic_old_disabled'" style="max-width: 1000px; margin: 30px auto; font-family: sans-serif; padding: 0 20px;">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
    <h1>魔术表</h1>
    <button @click="page = 'character'" style="padding: 8px 16px;">返回角色</button>
  </div>
  <p style="color: #666; margin-bottom: 25px; font-size: 14px;">
    分级说明：一、二册 = 日常　｜　三册 = 专业　｜　四、五册 = 军工　｜　六册 = 神域
  </p>

  <div v-for="(vol, key) in magicList" :key="key" style="margin-bottom: 40px;">
    <h2 style="border-bottom: 2px solid #9c27b0; padding-bottom: 8px; color: #7b1fa2;">
      {{ vol.title }}
    </h2>

    <div v-if="vol.spells && vol.spells.length > 0">
      <div v-for="(m, i) in vol.spells" :key="i"
           style="border: 1px solid #e1bee7; border-radius: 8px; padding: 14px; margin: 12px 0; background: #faf5ff; text-align: center;">
        <div style="font-weight: bold; font-size: 16px; color: #6a1b9a; margin-bottom: 6px;">{{ m.name }}</div>
        <div style="margin-bottom: 8px;">
          <span style="background: #ce93d8; color: #4a148c; padding: 3px 10px; border-radius: 12px; font-size: 12px;">
            {{ m.type }}
          </span>
        </div>
        <div style="font-size: 14px; line-height: 1.6; color: #333; margin-bottom: 12px;">{{ m.desc }}</div>
        <button type="button" @click="addMagicSpell(m, vol.title)"
                style="padding: 8px 18px; background: #9c27b0; color: white; border: none; border-radius: 4px; cursor: pointer;">
          添加
        </button>
      </div>
    </div>

    <div v-else style="padding: 20px; background: #f3e5f5; border-radius: 8px; color: #7b1fa2; text-align: center;">
      本册内容目前空缺，仅保留分类框架。
    </div>
  </div>
</div>

  <!-- Buff表页面 -->
<div v-else-if="page === 'buff'" style="max-width: 1100px; margin: 30px auto; font-family: sans-serif; padding: 0 20px;">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
    <h1>Buff 表</h1>
    <button @click="backToCharacter" style="padding: 8px 16px;">返回角色</button>
  </div>

  <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px;">
    <!-- 红 · 伤害增益 -->
    <div>
      <h2 style="color: #f44336; border-bottom: 2px solid #f44336; padding-bottom: 8px;">红 · 伤害增益</h2>
      <div v-for="(b, i) in buffList.red" :key="'r'+i"
           style="border: 1px solid #ffcdd2; border-radius: 8px; padding: 12px; margin-bottom: 10px; background: #fff5f5;">
        <strong style="color: #c62828;">{{ b.name }}</strong>
        <div style="font-size: 13px; margin-top: 6px; line-height: 1.5;">{{ b.desc }}</div>
      </div>
    </div>

    <!-- 绿 · 恢复增益 -->
    <div>
      <h2 style="color: #4CAF50; border-bottom: 2px solid #4CAF50; padding-bottom: 8px;">绿 · 恢复增益</h2>
      <div v-for="(b, i) in buffList.green" :key="'g'+i"
           style="border: 1px solid #c8e6c9; border-radius: 8px; padding: 12px; margin-bottom: 10px; background: #f1f8e9;">
        <strong style="color: #2e7d32;">{{ b.name }}</strong>
        <div style="font-size: 13px; margin-top: 6px; line-height: 1.5;">{{ b.desc }}</div>
      </div>
    </div>

    <!-- 金 · 其他 -->
    <div>
      <h2 style="color: #ff9800; border-bottom: 2px solid #ff9800; padding-bottom: 8px;">金 · 其他</h2>
      <div v-for="(b, i) in buffList.gold" :key="'y'+i"
           style="border: 1px solid #ffe0b2; border-radius: 8px; padding: 12px; margin-bottom: 10px; background: #fff8e1;">
        <strong style="color: #ef6c00;">{{ b.name }}</strong>
        <div style="font-size: 13px; margin-top: 6px; line-height: 1.5;">{{ b.desc }}</div>
      </div>
    </div>
  </div>
</div>
<div v-else-if="page === 'passive'" style="max-width: 900px; margin: 30px auto; padding: 0 20px; font-family: sans-serif;">
  <div style="display: flex; justify-content: space-between; align-items: center;">
    <h1>被动技能</h1>
    <button @click="page = 'character'" style="padding: 8px 16px;">返回角色</button>
  </div>
  <div style="display: flex; gap: 8px; margin: 16px 0;">
    <button v-for="t in ['I','II','III']" :key="t" @click="skillPageTab = t"
            :style="{ padding: '8px 14px', cursor: 'pointer', background: skillPageTab === t ? '#5c6bc0' : '#eee', color: skillPageTab === t ? '#fff' : '#333', border: 'none', borderRadius: '4px' }">
      被动页 {{ t }}
    </button>
  </div>
  <div v-for="skill in passiveSkillList[skillPageTab]" :key="skill.name"
     style="border: 1px solid #e0e0e0; border-radius: 8px; padding: 14px; margin-bottom: 10px; text-align: center;">
  <div style="font-weight: bold; font-size: 16px; margin-bottom: 8px;">{{ skill.name }}</div>
  <div style="font-size: 14px; color: #555; line-height: 1.6; margin-bottom: 12px;">{{ skill.desc }}</div>
  <button @click="addAbilitySkill(skillPageTab, skill)"
          style="padding: 8px 18px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer;">
    添加
  </button>
</div>
</div>

<div v-else-if="page === 'hero'" style="max-width: 900px; margin: 30px auto; padding: 0 20px; font-family: sans-serif;">
  <div style="display: flex; justify-content: space-between; align-items: center;">
    <h1>英雄技能</h1>
    <button @click="page = 'character'" style="padding: 8px 16px;">返回角色</button>
  </div>
  <div v-for="skill in heroSkillList" :key="skill.name"
     style="border: 1px solid #ffe0b2; border-radius: 8px; padding: 14px; margin: 12px 0; background: #fff8e1; text-align: center;">
  <div style="font-weight: bold; font-size: 16px; margin-bottom: 8px;">{{ skill.name }}</div>
  <div style="font-size: 14px; color: #555; line-height: 1.6; margin-bottom: 12px;">{{ skill.desc }}</div>
  <button @click="addAbilitySkill('hero', skill)"
          style="padding: 8px 18px; background: #ff9800; color: white; border: none; border-radius: 4px; cursor: pointer;">
    添加
  </button>
</div>
</div>
<!-- 员工手册 -->
<div v-else-if="page === 'handbook'" style="max-width: 900px; margin: 30px auto; font-family: sans-serif; padding: 0 20px 40px;">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
    <h1>解体熔炉 · 员工手册</h1>
    <button @click="backFromHandbook" style="padding: 8px 16px;">
      {{ handbookClass ? '返回手册' : '返回' }}
    </button>
  </div>

  <!-- 职业介绍 -->
  <div v-if="handbookClass">
    <h2>{{ handbookClass }}</h2>
    <div v-if="classTemplates[handbookClass]" style="padding: 16px; background: #fafafa; border-radius: 8px; border: 1px solid #eee;">
      <p style="color: #666;">{{ classTemplates[handbookClass].description || '暂无简介' }}</p>
      <p><strong>主属性：</strong>{{ classTemplates[handbookClass].mainAttribute || '—' }}</p>
      <p><strong>可装备：</strong>{{ classTemplates[handbookClass].equipment || '—' }}</p>

      <div v-if="classTemplates[handbookClass].levelRewards && classTemplates[handbookClass].levelRewards.length" style="margin-top: 16px;">
        <strong>等级奖励</strong>
        <div v-for="(r, i) in classTemplates[handbookClass].levelRewards" :key="i"
             style="margin: 10px 0; padding: 10px; background: white; border-radius: 6px; white-space: pre-line;">
          <strong>LVL {{ r.level }}</strong>
          <div>{{ r.content }}</div>
        </div>
      </div>

      <div v-if="classTemplates[handbookClass].subclasses && classTemplates[handbookClass].subclasses.length" style="margin-top: 16px;">
        <strong>子职</strong>
        <div v-for="(sub, i) in classTemplates[handbookClass].subclasses" :key="i"
             style="margin: 8px 0; padding: 10px; background: white; border-left: 4px solid #9c27b0; white-space: pre-line;">
          <strong>{{ sub.name }}</strong>
          <div>{{ sub.desc }}</div>
        </div>
      </div>
    </div>
    <div v-else style="padding: 20px; color: #888;">
      「{{ handbookClass }}」职业详细数据待补。
    </div>
  </div>

  <!-- 目录正文 -->
  <div v-else>
    <h2 style="border-bottom: 2px solid #5c6bc0; padding-bottom: 8px;">Chapter I：工作概论</h2>
    <p>本公司旨在解决影响人类日常生活的有害神秘。工作内容包括：维护公司利益、解决神秘事件、协助警方处理神秘相关案件。</p>
    <p>发现可疑人员请立即联系当地警方。工作准则：<strong>先观察，再行动。</strong></p>

    <h2 style="border-bottom: 2px solid #5c6bc0; padding-bottom: 8px; margin-top: 32px;">Chapter II：工作流程</h2>
    <p style="color: #666; font-size: 14px;">点击职业名可查看详细介绍</p>

    <h3>职业</h3>
    <p>角色在创建时可选择一个职业，确认后锁定。每个职业拥有独特的战斗能力、基础 ATK/SPD/AP 以及移动与攻击的 AP 消耗。具体内容请在角色卡的「职业」页查看。</p>

    <h3>近战型</h3>
    <p>
      <button type="button" @click="openClassInHandbook('剑士')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">剑士（完）</button>
      — 长剑，可使用 buff。子职：决斗者、重剑士
    </p>
    <p>
      <button type="button" @click="openClassInHandbook('长枪兵')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">长枪兵（补）</button>
      — AoE，可使用 buff
    </p>
    <p>
      <button type="button" @click="openClassInHandbook('格斗家')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">格斗家（补）</button>
      — 近身拳法，可使用 buff
    </p>

    <h3>射手型</h3>
    <p>
      <button type="button" @click="openClassInHandbook('射手')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">射手（施工）</button>
      ·
      <button type="button" @click="openClassInHandbook('狙击手')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">狙击手（完）</button>
      ·
      <button type="button" @click="openClassInHandbook('指挥官')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">指挥官（补）</button>
    </p>

    <h3>特化型</h3>
    <p>
      <button type="button" @click="openClassInHandbook('斥候')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">斥候（补）</button>
      ·
      <button type="button" @click="openClassInHandbook('处刑者')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">处刑者（完）</button>
      ·
      <button type="button" @click="openClassInHandbook('赏金猎人')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">赏金猎人（完）</button>
    </p>

    <h3>魔术使</h3>
    <p>
      <button type="button" @click="openClassInHandbook('魔术师')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">魔术师（完）</button>
      ·
      <button type="button" @click="openClassInHandbook('术士')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">术士（补）</button>
      ·
      <button type="button" @click="openClassInHandbook('萨满')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">萨满（补）</button>
      ·
      <button type="button" @click="openClassInHandbook('Code Wizard')" style="background: none; border: none; color: #5c6bc0; cursor: pointer; text-decoration: underline; padding: 0; font-size: 16px;">Code Wizard（补）</button>
    </p>

    <h3>伤害类型</h3>
    <div v-for="dt in damageTypes" :key="dt.name" style="margin: 8px 0; padding: 10px; background: #fafafa; border-radius: 6px;">
      <strong>{{ dt.name }}</strong>：{{ dt.desc }}
    </div>

    <h3>属性与派生</h3>
    <p>每名玩家初始拥有 88 点可分配属性值，可手动选择某一种属性为主属性。</p>
    <p>力量 1 点 = 2 HP　｜　智力 1 点 = 0.5 RES　｜　敏捷 1 点 = 0.1 SPD</p>
    <p>ATK = 10 + 主属性 ÷ 4（向下取整）+ 武器/技能提供的加值</p>
    <p>ATK 加值 = ATK ÷ 5</p>
    <p>随机属性时，单一属性不可低于 14。</p>

    <h3>检定</h3>
    <p>公式：1d20 + 技能值 ≥ 难度则成功。</p>
    <p>技能默认 1，创建时有 15 点可分配（单技能最高 5），最终上限 13。</p>
    <p>简单难度 10～　｜　挑战难度 15～　｜　困难难度 18～</p>
    <p>每次检定成功可获得 1 点技能点，用于提升任意检定技能等级。</p>

    <h3>装备栏位</h3>
    <p>头盔 / 胸甲 / 护腿 / 主手 / 副手 / 护身符（提供额外增益）/ 背包</p>
    <p>主手可选：刀剑（长剑/刺剑/大剑）、长枪（长枪/骑枪）、枪械（手枪/冲锋枪/霰弹枪/步枪/狙击枪）、斧子（巨斧/手斧）、魔导用具（魔杖/活体魔导书/硬册魔导书/魔导键）</p>
    <p>副手可选：刀剑（长剑/刺剑/匕首）、枪械（手枪/冲锋枪/霰弹枪）、斧子（手斧）、魔导用具（魔杖/活体魔导书/硬册魔导书）、盾牌（长盾/小盾）</p>
    <p>同一物品不能同时装备在多个栏位。未装备时显示「无物品」，点击才弹出该角色实际拥有的分类。</p>

    <h3>背包</h3>
    <p>未装备背包：5 格。「解体炉制式基础背包」：45 格 + 10 超重格。</p>
    <p>装备栏物品不占背包格。超出正常格后进入超重格，超重格满则无法再获得物品。</p>
    <p>物品按种类显示 32×32 迷你图标。</p>

    <h3>技能</h3>
    <p>玩家可从技能库中选择主动技能与被动技能构成。同时可根据主属性数值选择对应的属性技能。</p>

    <h3>回合行动</h3>
    <p>每名玩家拥有 10 点 AP，可在自己的回合中进行：</p>
    <ul>
      <li>移动：每回合初次移动的 3 格消耗 3 AP，后续每 2 格消耗 4 AP</li>
      <li>攻击：3 AP（每回合仅一次）</li>
      <li>进食：1 AP（无次数限制）</li>
      <li>使用道具：根据道具不同消耗不定 AP（每回合仅一次）</li>
      <li>使用技能：消耗不定 AP（每回合仅一次）</li>
    </ul>
    <p>移动与进食无次数限制。</p>
  </div>
</div>
</template>
