# Parkinson.github.io
帕金森自测网站（试验版）
// 完整PD风险评估网站（React + Tailwind CSS）

import React, { useState } from 'react';
import {
  Activity,
  Brain,
  ShieldCheck,
  HeartPulse,
  Phone,
  Hospital,
  BookOpen,
  AlertTriangle,
} from 'lucide-react';

export default function PDWebsite() {
  const questions = [
    {
      category: '运动症状',
      items: [
        '是否出现静止时手抖（如手放松时不自主颤抖）？',
        '是否感觉动作变慢，例如穿衣、走路、写字变迟缓？',
        '是否出现肌肉僵硬或四肢发紧？',
        '走路时是否容易小步前倾或难以停下？',
        '是否出现平衡能力下降、容易跌倒？',
        '写字是否越来越小、越来越密？',
        '是否出现面部表情减少、显得“面具脸”？',
        '说话声音是否变小、变含糊？',
      ],
    },
    {
      category: '非运动症状',
      items: [
        '近几年是否明显嗅觉减退？',
        '是否长期存在便秘问题？',
        '是否经常失眠或睡眠质量下降？',
        '睡眠中是否会大喊、挥拳或做出明显动作？',
        '是否经常感到焦虑、抑郁或情绪低落？',
        '是否出现记忆力下降或注意力减退？',
      ],
    },
    {
      category: '危险因素',
      items: [
        '家族中是否有人患有帕金森病？',
        '年龄是否超过60岁？',
        '是否长期接触农药、重金属等化学物质？',
        '是否有长期吸烟或饮酒史？',
      ],
    },
  ];

  const [answers, setAnswers] = useState({});
  const [submitted, setSubmitted] = useState(false);

  const selectAnswer = (index, value) => {
    setAnswers({
      ...answers,
      [index]: value,
    });
  };

  const score = Object.values(answers).filter((v) => v === 'yes').length;

  const getResult = () => {
    if (score <= 2) {
      return {
        level: '低风险',
        color: 'text-green-600',
        bg: 'bg-green-50',
        text: '目前帕金森病相关风险较低，建议保持规律作息、健康饮食及适度运动。',
      };
    }

    if (score <= 5) {
      return {
        level: '中等风险',
        color: 'text-yellow-600',
        bg: 'bg-yellow-50',
        text: '存在部分帕金森病相关表现，建议前往神经内科进一步咨询。',
      };
    }

    return {
      level: '高风险',
      color: 'text-red-600',
      bg: 'bg-red-50',
      text: '存在较多帕金森病相关症状，建议尽快前往医院进行专业评估。',
    };
  };

  const result = getResult();

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-100 via-blue-50 to-indigo-100">
      {/* 顶部导航 */}
      <nav className="bg-blue-700 text-white px-8 py-5 shadow-lg">
        <div className="max-w-7xl mx-auto flex justify-between items-center">
          <div className="flex items-center gap-3">
            <Brain className="w-8 h-8" />
            <h1 className="text-2xl font-bold">PD Care</h1>
          </div>

          <div className="hidden md:flex gap-8 text-sm">
            <a href="#home">首页</a>
            <a href="#assessment">风险评估</a>
            <a href="#science">疾病科普</a>
            <a href="#help">就医帮助</a>
          </div>
        </div>
      </nav>

      {/* Hero区域 */}
      <section
        id="home"
      >
        <div className="absolute inset-0 overflow-hidden pointer-events-none">
          <div className="absolute -top-32 -left-32 w-96 h-96 bg-white/10 rounded-full blur-3xl"></div>
          <div className="absolute bottom-0 right-0 w-[500px] h-[500px] bg-cyan-300/10 rounded-full blur-3xl"></div>
        </div>

        <section id="home"
        className="relative overflow-hidden bg-gradient-to-br from-blue-700 via-indigo-700 to-violet-700 text-white py-28 px-6"
      >
        <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 className="text-5xl font-bold leading-tight mb-6">
              帕金森病
              <br />
              风险自测与健康科普平台
            </h2>

            <p className="text-lg leading-relaxed text-blue-100 mb-8">
              提供PD早期风险筛查、症状识别、疾病科普与健康指导。
              帮助公众提高对帕金森病的认知与重视。
            </p>

            <a
              href="#assessment"
              className="bg-white text-blue-700 px-8 py-4 rounded-2xl font-bold shadow-xl hover:scale-105 transition-all inline-block"
            >
              开始风险评估
            </a>
          </div>

          <div className="bg-white/10 backdrop-blur-2xl rounded-[40px] p-8 border border-white/20 shadow-2xl">
            <div className="grid grid-cols-2 gap-6">
              <div className="bg-white/10 rounded-2xl p-5">
                <Activity className="w-10 h-10 mb-3" />
                <div className="text-3xl font-bold">10+</div>
                <div className="text-sm text-blue-100 mt-2">
                  风险评估指标
                </div>
              </div>

              <div className="bg-white/10 rounded-2xl p-5">
                <ShieldCheck className="w-10 h-10 mb-3" />
                <div className="text-3xl font-bold">AI</div>
                <div className="text-sm text-blue-100 mt-2">
                  智能风险分析
                </div>
              </div>

              <div className="bg-white/10 rounded-2xl p-5">
                <HeartPulse className="w-10 h-10 mb-3" />
                <div className="text-3xl font-bold">PD</div>
                <div className="text-sm text-blue-100 mt-2">
                  神经健康关注
                </div>
              </div>

              <div className="bg-white/10 rounded-2xl p-5">
                <Hospital className="w-10 h-10 mb-3" />
                <div className="text-3xl font-bold">24h</div>
                <div className="text-sm text-blue-100 mt-2">
                  在线风险筛查
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* 风险评估 */}
      <section id="assessment" className="py-20 px-6">
        <div className="max-w-4xl mx-auto">
          <div className="text-center mb-14">
            <h2 className="text-4xl font-bold text-slate-800 mb-4">
              PD风险评估
            </h2>
            <p className="text-slate-600 text-lg">
              请根据近年的身体情况进行选择。
            </p>
          </div>

          <div className="space-y-6">
            {questions.map((group, groupIndex) => (
              <div key={groupIndex} className="mb-12">
                <div className="flex items-center gap-4 mb-6">
                  <div className="w-12 h-12 rounded-2xl bg-blue-700 text-white flex items-center justify-center font-bold text-xl shadow-lg">
                    {groupIndex + 1}
                  </div>

                  <h3 className="text-3xl font-bold text-slate-800">
                    {group.category}
                  </h3>
                </div>

                <div className="space-y-6">
                  {group.items.map((question, index) => {
                    const globalIndex = `${groupIndex}-${index}`;

                    return (
                      <div
                        key={globalIndex}
                        className="bg-white/80 backdrop-blur-xl border border-white/40 rounded-[32px] shadow-xl p-8 hover:shadow-2xl transition-all duration-300 hover:-translate-y-1"
                      >
                        <div className="flex items-start justify-between gap-6 flex-wrap">
                          <div className="text-lg font-semibold text-slate-800 leading-relaxed flex-1">
                            {index + 1}. {question}
                          </div>

                          <div className="flex gap-4">
                            <button
                              onClick={() => selectAnswer(globalIndex, 'yes')}
                              className={`px-8 py-3 rounded-2xl font-semibold transition-all duration-300 shadow-md ${
                                answers[globalIndex] === 'yes'
                                  ? 'bg-gradient-to-r from-rose-500 to-red-500 text-white scale-105'
                                  : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                              }`}
                            >
                              是
                            </button>

                            <button
                              onClick={() => selectAnswer(globalIndex, 'no')}
                              className={`px-8 py-3 rounded-2xl font-semibold transition-all duration-300 shadow-md ${
                                answers[globalIndex] === 'no'
                                  ? 'bg-gradient-to-r from-emerald-500 to-green-500 text-white scale-105'
                                  : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                              }`}
                            >
                              否
                            </button>
                          </div>
                        </div>
                      </div>
                    );
                  })}
                </div>
              </div>
            ))}
          </div>

          <div className="text-center mt-10">
            <button
              onClick={() => setSubmitted(true)}
              className="bg-gradient-to-r from-blue-600 to-indigo-600 hover:scale-105 text-white text-xl font-bold px-12 py-5 rounded-3xl shadow-2xl transition-all duration-300"
            >
              查看评估结果
            </button>
          </div>

          {submitted && (
            <div
              className={`mt-12 rounded-3xl p-10 shadow-xl ${result.bg}`}
            >
              <h3 className="text-3xl font-bold mb-6 text-slate-800">
                风险评估结果
              </h3>

              <div className="text-xl mb-4">
                总得分：
                <span className="font-bold">{score} / 10</span>
              </div>

              <div className={`text-4xl font-bold mb-6 ${result.color}`}>
                {result.level}
              </div>

              <p className="text-lg text-slate-700 leading-relaxed mb-6">
                {result.text}
              </p>

              <div className="bg-white border border-yellow-300 rounded-2xl p-5 flex gap-4">
                <AlertTriangle className="text-yellow-600 w-8 h-8" />
                <div className="text-slate-700 leading-relaxed">
                  本系统仅用于初步筛查与健康科普，不能替代专业医生诊断。
                  如存在明显症状，请及时前往医院神经内科就诊。
                </div>
              </div>
            </div>
          )}
        </div>
      </section>

      {/* 科普模块 */}
      <section id="science" className="bg-white py-20 px-6">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-14">
            <h2 className="text-4xl font-bold text-slate-800 mb-4">
              帕金森病科普
            </h2>
            <p className="text-slate-600 text-lg">
              了解PD相关知识，提高疾病认知。
            </p>
          </div>

          <div className="grid md:grid-cols-3 gap-8">
            <div className="bg-slate-50 rounded-3xl p-8 shadow-lg">
              <Brain className="w-12 h-12 text-blue-700 mb-5" />
              <h3 className="text-2xl font-bold mb-4">什么是PD？</h3>
              <p className="text-slate-600 leading-relaxed">
                帕金森病是一种常见的神经系统退行性疾病，主要影响运动功能。
              </p>
            </div>

            <div className="bg-slate-50 rounded-3xl p-8 shadow-lg">
              <Activity className="w-12 h-12 text-blue-700 mb-5" />
              <h3 className="text-2xl font-bold mb-4">常见症状</h3>
              <p className="text-slate-600 leading-relaxed">
                包括静止性震颤、动作迟缓、肌强直以及姿势平衡障碍等。
              </p>
            </div>

            <div className="bg-slate-50 rounded-3xl p-8 shadow-lg">
              <BookOpen className="w-12 h-12 text-blue-700 mb-5" />
              <h3 className="text-2xl font-bold mb-4">早期干预</h3>
              <p className="text-slate-600 leading-relaxed">
                早期发现并规范治疗，有助于延缓疾病进展并改善生活质量。
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* 联系区域 */}
      <section id="help" className="py-20 px-6">
        <div className="max-w-4xl mx-auto bg-blue-700 rounded-3xl p-12 text-white text-center shadow-2xl">
          <Hospital className="w-16 h-16 mx-auto mb-6" />

          <h2 className="text-4xl font-bold mb-6">
            需要进一步帮助？
          </h2>

          <p className="text-blue-100 text-lg leading-relaxed mb-8">
            若存在明显手抖、动作迟缓、步态异常等情况，建议尽快前往医院神经内科就诊。
          </p>

          <div className="flex justify-center gap-6 flex-wrap">
            <button className="bg-white text-blue-700 px-8 py-4 rounded-2xl font-bold shadow-lg flex items-center gap-3">
              <Hospital className="w-5 h-5" />
              查找医院
            </button>

            <button className="bg-blue-600 border border-white/30 px-8 py-4 rounded-2xl font-bold flex items-center gap-3">
              <Phone className="w-5 h-5" />
              在线咨询
            </button>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-slate-900 text-slate-400 py-10 px-6 text-center">
        <div className="max-w-6xl mx-auto">
          <div className="text-lg mb-4 text-white font-semibold">
            PD Care © 2026
          </div>

          <p className="leading-relaxed text-sm">
            本网站仅用于帕金森病健康科普与风险筛查，不构成医学诊断意见。
          </p>
        </div>
      </footer>
    </div>
  );
}


// =========================
// 以下保留微信小程序版本
// =========================

// 微信小程序版本（pages/index/index.js）
Page({
  data: {
    questions: [
      {
        id: 1,
        text: '是否出现静止时手抖（如手放松时不自主颤抖）？',
      },
      {
        id: 2,
        text: '是否感觉动作变慢，例如穿衣、走路、写字变迟缓？',
      },
      {
        id: 3,
        text: '是否出现肌肉僵硬或四肢发紧？',
      },
      {
        id: 4,
        text: '走路时是否容易小步前倾或难以停下？',
      },
      {
        id: 5,
        text: '是否出现平衡能力下降、容易跌倒？',
      },
      {
        id: 6,
        text: '近几年是否明显嗅觉减退？',
      },
      {
        id: 7,
        text: '睡眠中是否会大喊、挥拳或做出明显动作？',
      },
      {
        id: 8,
        text: '是否长期存在便秘问题？',
      },
      {
        id: 9,
        text: '家族中是否有人患有帕金森病？',
      },
      {
        id: 10,
        text: '是否超过60岁？',
      },
    ],

    answers: {},
    score: 0,
    result: '',
    description: '',
    submitted: false,
  },

  selectAnswer(e) {
    const id = e.currentTarget.dataset.id;
    const value = e.currentTarget.dataset.value;

    const answers = this.data.answers;
    answers[id] = value;

    this.setData({
      answers,
    });
  },

  submitTest() {
    let score = 0;

    Object.values(this.data.answers).forEach((item) => {
      if (item === 'yes') {
        score += 1;
      }
    });

    let result = '';
    let description = '';

    if (score <= 2) {
      result = '低风险';
      description = '目前帕金森病相关风险较低，建议保持健康生活方式并定期体检。';
    } else if (score <= 5) {
      result = '中等风险';
      description = '存在部分帕金森病相关症状或危险因素，建议前往神经内科进一步咨询。';
    } else {
      result = '高风险';
      description = '存在较多帕金森病相关表现，建议尽快到医院神经内科进行专业评估。';
    }

    this.setData({
      score,
      result,
      description,
      submitted: true,
    });
  },
});


/* pages/index/index.wxml */

<view class="container">
  <view class="header">
    <view class="title">帕金森病（PD）风险自测</view>
    <view class="subtitle">
      本工具仅用于健康科普与初步风险评估，不能替代医生诊断。
    </view>
  </view>

  <block wx:for="{{questions}}" wx:key="id">
    <view class="card">
      <view class="question">
        {{item.id}}. {{item.text}}
      </view>

      <view class="btn-group">
        <button
          class="yes-btn {{answers[item.id] === 'yes' ? 'active-yes' : ''}}"
          data-id="{{item.id}}"
          data-value="yes"
          bindtap="selectAnswer"
        >
          是
        </button>

        <button
          class="no-btn {{answers[item.id] === 'no' ? 'active-no' : ''}}"
          data-id="{{item.id}}"
          data-value="no"
          bindtap="selectAnswer"
        >
          否
        </button>
      </view>
    </view>
  </block>

  <button class="submit-btn" bindtap="submitTest">
    查看评估结果
  </button>

  <view wx:if="{{submitted}}" class="result-card">
    <view class="result-title">风险评估结果</view>

    <view class="score">
      总得分：{{score}} / 10
    </view>

    <view class="risk-level">
      {{result}}
    </view>

    <view class="description">
      {{description}}
    </view>

    <view class="warning">
      注意：本系统仅为初步筛查工具，不能用于确诊帕金森病。
      若存在明显症状，请及时前往医院神经内科就诊。
    </view>
  </view>
</view>


/* pages/index/index.wxss */

page {
  background: #f3f4f6;
}

.container {
  padding: 30rpx;
}

.header {
  text-align: center;
  margin-bottom: 40rpx;
}

.title {
  font-size: 44rpx;
  font-weight: bold;
  color: #1e293b;
  margin-bottom: 20rpx;
}

.subtitle {
  font-size: 28rpx;
  color: #64748b;
  line-height: 1.6;
}

.card {
  background: white;
  border-radius: 24rpx;
  padding: 30rpx;
  margin-bottom: 25rpx;
  box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.05);
}

.question {
  font-size: 32rpx;
  color: #1e293b;
  margin-bottom: 25rpx;
  line-height: 1.6;
}

.btn-group {
  display: flex;
  gap: 20rpx;
}

button {
  border-radius: 18rpx;
}

.yes-btn,
.no-btn {
  flex: 1;
  background: #e2e8f0;
  color: #334155;
}

.active-yes {
  background: #ef4444 !important;
  color: white !important;
}

.active-no {
  background: #22c55e !important;
  color: white !important;
}

.submit-btn {
  margin-top: 40rpx;
  background: #2563eb;
  color: white;
  border-radius: 22rpx;
  font-size: 34rpx;
  height: 90rpx;
  line-height: 90rpx;
}

.result-card {
  background: white;
  margin-top: 40rpx;
  padding: 35rpx;
  border-radius: 24rpx;
}

.result-title {
  font-size: 40rpx;
  font-weight: bold;
  margin-bottom: 20rpx;
}

.score {
  font-size: 32rpx;
  margin-bottom: 20rpx;
}

.risk-level {
  font-size: 42rpx;
  font-weight: bold;
  color: #dc2626;
  margin-bottom: 20rpx;
}

.description {
  font-size: 30rpx;
  color: #334155;
  line-height: 1.7;
}

.warning {
  margin-top: 30rpx;
  background: #fef9c3;
  padding: 25rpx;
  border-radius: 18rpx;
  color: #854d0e;
  line-height: 1.7;
  font-size: 26rpx;
}


/* app.json */

{
  "pages": [
    "pages/index/index"
  ],
  "window": {
    "navigationBarTitleText": "PD风险评估",
    "navigationBarBackgroundColor": "#2563eb",
    "navigationBarTextStyle": "white",
    "backgroundColor": "#f3f4f6"
  },
  "style": "v2",
  "sitemapLocation": "sitemap.json"
}


/* app.js */

App({})


/* app.wxss */

page {
  font-family: Arial, sans-serif;
}

