<template>
    <div>
        <enrollmentHero :title="t('attestation.title')" />
        <div class="py-20 bg-white">
            <div class="w-full flex justify-center">
                <div class="w-full md:w-3/4 px-4 md:px-0 flex flex-col gap-12">
                    <div class="flex flex-col gap-4 max-w-3xl">
                        <h2 class="text-3xl md:text-4xl font-bold text-balance">{{ t('attestation.heading') }}</h2>
                        <p class="text-lg text-pretty">{{ t('attestation.text') }}</p>
                    </div>

                    <div class="grid grid-cols-[minmax(0,1fr)] lg:grid-cols-[16rem_minmax(0,1fr)] gap-10 lg:gap-16">
                        <!-- Section index -->
                        <nav :aria-label="t('attestation.sections')" class="hidden lg:block sticky top-28 self-start">
                            <p class="font-bold mb-4">{{ t('attestation.sections') }}</p>
                            <ol class="flex flex-col gap-3 border-l border-[#D9DEE4]">
                                <li v-for="(g, i) in GROUPS" :key="g.id">
                                    <a :href="`#${g.id}`" class="block -ml-px pl-4 border-l border-transparent hover:border-[#E87C43] hover:text-[#E87C43]">
                                        {{ i + 1 }}. {{ tr(g.title) }}
                                    </a>
                                </li>
                            </ol>
                            <a :href="href({ id: ROOT, type: 'folder' })" target="_blank" rel="noopener"
                                class="inline-block mt-6 font-semibold underline underline-offset-4 hover:text-[#E87C43]">{{ t('attestation.openAll') }}</a>
                            <div class="mt-10 flex flex-col gap-2 text-sm">
                                <p class="font-bold">{{ t('attestation.contact') }}</p>
                                <a href="tel:+77750072377" class="hover:text-[#E87C43]">+7 775 007 23 77</a>
                                <a href="https://wa.me/77003357676" target="_blank" rel="noopener" class="hover:text-[#E87C43]">WhatsApp</a>
                            </div>
                        </nav>

                        <div class="flex flex-col gap-14">
                            <section v-for="(g, i) in GROUPS" :key="g.id" :id="g.id" class="scroll-mt-28">
                                <div class="flex flex-wrap items-baseline justify-between gap-x-6 gap-y-2 mb-4">
                                    <h3 class="text-2xl font-bold text-balance">{{ i + 1 }}. {{ tr(g.title) }}</h3>
                                    <a :href="href({ id: g.folder, type: 'folder' })" target="_blank" rel="noopener"
                                        class="shrink-0 text-sm font-semibold underline underline-offset-4 hover:text-[#E87C43]">{{ t('attestation.openSection') }}</a>
                                </div>
                                <ul class="border-t border-[#D9DEE4]">
                                    <li v-for="item in g.items" :key="item.id" class="border-b border-[#D9DEE4]">
                                        <a :href="href(item)" target="_blank" rel="noopener" class="group flex items-center gap-4 md:gap-6 py-4">
                                            <span class="shrink-0 w-12 h-14 rounded-md bg-[#F3F5F8] text-[#E87C43] font-bold text-xs uppercase flex items-center justify-center" aria-hidden="true">
                                                <svg v-if="item.type === 'folder'" viewBox="0 0 24 24" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"><path d="M3 7a2 2 0 0 1 2-2h4l2 2h8a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z" /></svg>
                                                <template v-else>{{ item.type }}</template>
                                            </span>
                                            <span class="flex-1 min-w-0">
                                                <span class="block text-lg font-semibold text-pretty group-hover:text-[#E87C43]">{{ tr(item.title) }}</span>
                                                <span class="block text-sm text-[#4A5361] mt-1">{{ item.type === 'folder' ? t('attestation.folder') : `${item.type.toUpperCase()} · Google Drive` }}</span>
                                            </span>
                                            <span class="shrink-0 hidden sm:inline font-semibold underline underline-offset-4 group-hover:text-[#E87C43]">{{ t('attestation.open') }}</span>
                                        </a>
                                    </li>
                                </ul>
                            </section>

                            <div class="lg:hidden flex flex-col gap-2">
                                <a :href="href({ id: ROOT, type: 'folder' })" target="_blank" rel="noopener"
                                    class="mb-6 font-semibold underline underline-offset-4 hover:text-[#E87C43] w-fit">{{ t('attestation.openAll') }}</a>
                                <p class="font-bold">{{ t('attestation.contact') }}</p>
                                <a href="tel:+77750072377" class="text-xl font-bold hover:text-[#E87C43] w-fit">+7 775 007 23 77</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <schoolFooter />
    </div>
</template>

<script setup>
import { useI18n } from 'vue-i18n';
import enrollmentHero from '../components/enrollmentHero.vue';
import schoolFooter from '../components/schoolFooter.vue';

const { t, locale } = useI18n();

// Documents live in the school's shared Google Drive folder (linked as "all documents",
// so sections added in Drive but not listed below are still reachable).
const ROOT = '1lpt176KcdSZIsbARL4cAK1dx0nlij4Up';
// `id` is the Drive folder/file id; `type` is 'folder' or the file extension.
const F = (id, ru, kz) => ({ id, type: 'folder', title: { ru, kz } });
const D = (id, type, ru, kz) => ({ id, type, title: { ru, kz } });

const GROUPS = [
    { id: 'general', folder: '1-LjkUlLIl-j3MQYzLCDudveOzQBI7wm2',
        title: { ru: 'Общая характеристика организации образования', kz: 'Білім беру ұйымының жалпы сипаттамасы' },
        items: [
            F('19yDwDyigGzjuwMCSW-j03kN4eM5FRsLS', 'Учредительные документы', 'Құрылтай құжаттары'),
            F('1sZD2j6cc4lUtfnB7DQYK0ERH09FtbqsL', 'Органы управления (педсовет, методсовет, попечительский совет, совет по этике)', 'Басқару органдары (педагогикалық кеңес, әдістемелік кеңес, қамқоршылық кеңес, әдеп жөніндегі кеңес)'),
            F('1UbtQkY38HiMRKRI6NrcIgA9z9yHyErXW', 'Сведения о руководителе', 'Басшы туралы мәліметтер'),
            F('10GCOU8R7oBwdag-lttkcM4bYrgEnYnik', 'План развития', 'Даму жоспары'),
        ] },
    { id: 'staff', folder: '1iPnCFLzw_b8z9nR68LR3K17UkBonBLKU',
        title: { ru: 'Кадровый состав и анализ кадрового потенциала', kz: 'Кадрлық құрам және кадрлық әлеуетті талдау' },
        items: [
            F('1lSci0wQuVfAzoJtZYAHTFPg2QZRx2tiw', 'Сведения о кадровом составе', 'Кадрлық құрам туралы мәліметтер'),
            F('1cqzsof0U9gxF0p3fSku7znDoWHsq5gYH', 'Документы педагогов (образование, категория, курсы)', 'Педагогтердің құжаттары (білімі, санаты, курстары)'),
            F('17X79aH6u7b2fq_HEIdN2wQmZPxmupkJY', 'Достижения учителей', 'Мұғалімдердің жетістіктері'),
            F('1y26iP1c_vQPXmYJJuz42DIhfDWuG813F', 'Достижения учащихся', 'Оқушылардың жетістіктері'),
            F('1Zv0gxY29-dtyi5XiP3yC9FOxD4bBlLlF', 'Повышение квалификации', 'Біліктілікті арттыру'),
            F('1tf_NbCtNoxNfcX1c9XpTjLRUcJV8BswB', 'Приказы', 'Бұйрықтар'),
        ] },
    { id: 'students', folder: '1bbjsCMGuRuQSqL4pDqAEO0ZyxUuZtZyJ',
        title: { ru: 'Контингент обучающихся', kz: 'Білім алушылар контингенті' },
        items: [
            F('1drEowWrA0Owy3u4kfdR_tlr2POSnjHis', 'Титульные листы', 'Титул парақтары'),
            D('1XKZklsXEU8sCFEpVO3hs5aAdpPuDFpVY', 'doc', 'Алфавитная книга 2022–2026', 'Әліпби кітабы 2022–2026'),
            D('1uaK7zRr0EEj_KGRG1sdRT2OUTnIJCuoE', 'pdf', 'Приложение 8. Структура контингента (подписано)', '8-қосымша. Контингент құрылымы (қол қойылған)'),
        ] },
    { id: 'teaching', folder: '1egqt0P8CqWyKk0igvg7nCgDYB06ggrnu',
        title: { ru: 'Учебно-методическая работа', kz: 'Оқу-әдістемелік жұмыс' },
        items: [
            F('19bKJRYIt-0nhQ8QJUyD_p6Tfg6zVwsZg', 'Рабочий учебный план', 'Жұмыс оқу жоспары'),
            F('1E3pa5A2i299oKW1_liL3_vf4bXssbYtT', 'Вариативный компонент', 'Вариативтік компонент'),
            F('11_Wnlpy0HRTuUAkp0xwPneyCvnos30Xq', 'Промежуточная аттестация', 'Аралық аттестаттау'),
            F('1YFOf40tZ3EPoeSntYvlfCew2Rg4z8E7l', 'Итоговая аттестация', 'Қорытынды аттестаттау'),
            F('1-Olgs99Ki7P40FQRvWSesIy8pMhN_K7n', 'Внутришкольный контроль', 'Мектепішілік бақылау'),
            F('1TcSavpAoOy3Esb8lHx0ofd0K54kfqfvT', 'Инклюзия', 'Инклюзия'),
            F('1KbH5mhY2dz9xgTVGp76bKUgqsGEHvr85', 'Приказ о начале и завершении учебного года', 'Оқу жылының басталуы мен аяқталуы туралы бұйрық'),
            F('17dU03w6i19xvWolt3vMyLLpg2mzhJnhr', 'Расписание уроков', 'Сабақ кестесі'),
            F('1WJV65nFXFOVBRzVrLyKlA4tTvTD2AtxF', 'Графики СОР и СОЧ', 'БЖБ және ТЖБ кестелері'),
            F('1AX1kp0gdnUmVLQrQDpen69NWcHuD8uOV', 'Журналы 2024–2025 учебного года', '2024–2025 оқу жылының журналдары'),
            D('1rCxexEiNo2qiy6OO4-ecpBU7hLzNqlvn', 'pdf', 'Количество часов ӨҚН и ЖЖЕ — сводная справка 2024–2027', 'ӨҚН және ЖЖЕ сағат саны – жиынтық анықтама 2024–2027'),
        ] },
    { id: 'upbringing', folder: '1j4yTlZcnP3LLP6tN-8Q3MSPYU9ZhX94A',
        title: { ru: 'Воспитательная работа', kz: 'Тәрбие жұмысы' },
        items: [
            F('14JDXbtCydh6KJA23M6tA4T7jXspyIK_V', 'План воспитательной работы', 'Тәрбие жұмысының жоспары'),
            F('1vxfZedByiSeOsI6O_Yq46OE9wtRP0IlH', 'Внеурочная деятельность', 'Сабақтан тыс жұмыс'),
            F('1-FdXzWxvCkZIYL99yN8piEEmbhcG-aLp', 'Договор с родителями', 'Ата-аналармен шарт'),
        ] },
    { id: 'facilities', folder: '18VVBwWGrOfi9bdJChY_YqDYPmn7uEhBG',
        title: { ru: 'Материально-техническое обеспечение', kz: 'Материалдық-техникалық қамтамасыз ету' },
        items: [
            F('1QsatPLSqd0xyBd-9zJSlABf-C9Oxp7Q_', 'Сведения о здании', 'Ғимарат туралы мәліметтер'),
            F('1Fzn3lDJe4XocMgDHWWg54exWbvT6LM_i', 'Оснащённость кабинетов', 'Кабинеттердің жабдықталуы'),
            F('14xcq1rXeK8HZI0zn-C7gNl7rQ_glsLyH', 'Медицинский кабинет', 'Медициналық кабинет'),
            F('1myOu5amSuHRE5TKg1FAil4hZ6Chxk04S', 'СЭС', 'СЭС'),
            F('1qfcfNcgi3GvvEHdQanSMCmHKoyyvTvR3', 'Пожарная безопасность', 'Өрт қауіпсіздігі'),
            F('19gYseNm5XMpMdeZ3vxePCEfazIq5ReeA', 'Питание', 'Тамақтану'),
            F('1PqCSNm2SWPvtZT7LjnQV-BpxUWdQI96J', 'Питьевой режим', 'Ауыз су режимі'),
            F('1BBqMkjljCllqhUGw4e0iepz0Ajny66eq', 'Антитеррористическая защищённость', 'Терроризмге қарсы қорғалу'),
            F('1eoHZwDHIdHOKwkLa3Hvd-wK-oe4VDv4S', 'Охрана', 'Күзет'),
            F('1aEYXYz0KaN5TBvYB8xYdeeZMqD9lfYKy', 'Условия для детей с ООП', 'ЕБҚ бар балаларға арналған жағдайлар'),
            F('17FdruRlSE0rx8afq5hGR0KIaWk4hL88v', 'Интернет', 'Интернет'),
            F('1W2UyBaxRMVCtudy9_E4WVyDe1IdUPh2C', 'Санузлы', 'Санитариялық тораптар'),
        ] },
    { id: 'resources', folder: '137bAR7Pu5qVBvBix2SbIQoQim4DLWJgs',
        title: { ru: 'Учебно-методические и информационные ресурсы', kz: 'Оқу-әдістемелік және ақпараттық ресурстар' },
        items: [
            F('17imzmNVw-Ud6wUpQRqLTiuTA_6K8PGEt', 'Библиотека', 'Кітапхана'),
            F('10yheZjQ6DfF0S6PDE1kj3Yy_P2Mpbelp', 'Цифровые ресурсы', 'Цифрлық ресурстар'),
            F('1OnIn2cvq19I8RRQTZT4YZ7kfzcwc4BAq', 'Интернет-ресурс и домен', 'Интернет-ресурс және домен'),
        ] },
    { id: 'testing', folder: '1dRe0HFJ4gSB1FrCHufMFV5Mg6QnX0W-f',
        title: { ru: 'Результаты компьютерного тестирования обучающихся 4 и 9 классов', kz: '4 және 9-сынып білім алушыларының компьютерлік тестілеу нәтижелері' },
        items: [
            D('1dKbAmrUxD6bFWLQu8AqrlPst6m3zcOfX', 'pdf', 'Приложение 13. Результаты тестирования, 4 класс (подписано)', '13-қосымша. Тестілеу нәтижелері, 4-сынып (қол қойылған)'),
            D('1rMw14gShdnBy7kw_3DXidtKMh4K_yu-v', 'pdf', 'Ведомость КТ, 4-А класс (18.11.2026)', 'КТ ведомосы, 4-А сынып (18.11.2026)'),
            D('1Sg2mqBez9_6zNCTPawwZ35AP8Y9uRG0i', 'pdf', 'Ведомость КТ, 4-Б класс (18.11.2026)', 'КТ ведомосы, 4-Б сынып (18.11.2026)'),
            D('1u_8NRLbRHRAhhACtR3LhMZbkH-OVe61U', 'pdf', 'Ведомость КТ, 4-В класс (18.11.2026)', 'КТ ведомосы, 4-В сынып (18.11.2026)'),
        ] },
    { id: 'self-assessment', folder: '1sv9ZfaUNRqsKSxFfacO87lMkJW2os-Tx',
        title: { ru: 'Сведения для самооценки', kz: 'Өзін-өзі бағалауға арналған мәліметтер' },
        items: [
            D('1ktqWL4uYplcezvNQsI8HqDiFThmd4ULi', 'docx', 'Отчёт по самооценке (на русском языке), 26.11.2026', 'Өзін-өзі бағалау есебі (орыс тілінде), 26.11.2026'),
            D('1dN8G-lcTa5ZJr2mR1AMHUp3sDvX-qKdt', 'pdf', 'Отчёт по самооценке (на казахском языке), часть 1 (с. 1–95)', 'Өзін-өзі бағалау есебі (қазақ тілінде), 1-бөлім (1–95 б.)'),
            D('1WbvzURXWiBd3ZMVLkVH_QIM1p2ApONTD', 'pdf', 'Отчёт по самооценке (на казахском языке), часть 2 (с. 96–110)', 'Өзін-өзі бағалау есебі (қазақ тілінде), 2-бөлім (96–110 б.)'),
            D('11XvUl4RamLsbVMICPb8cHfWR7NTXYy13', 'pdf', 'Отчёт по самооценке (на казахском языке), часть 3 (с. 111–127)', 'Өзін-өзі бағалау есебі (қазақ тілінде), 3-бөлім (111–127 б.)'),
        ] },
];

const tr = (title) => title[locale.value] || title.ru;
const href = (item) => item.type === 'folder'
    ? `https://drive.google.com/drive/folders/${item.id}`
    : `https://drive.google.com/file/d/${item.id}/view`;
</script>
